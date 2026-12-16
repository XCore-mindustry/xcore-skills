---
name: xcore-mindustry-concurrency
description: Rules for thread safety, asynchronous I/O, and non-blocking operations in Mindustry plugins (XCore, Sentinel, HexedCore and other gamemodes). Use whenever writing database, network, Redis, or heavy computational logic.
---

# Mindustry Main Thread Safety & Async Architecture

## Core Invariant: NEVER BLOCK THE GAME TICK
Mindustry executes the entire game simulation loop, packet processing, and event dispatch on a single primary thread ("main thread", 60 TPS). Any pause stalls the game for all players.

### Strict Prohibitions on the Main Thread:
1. **NEVER** call `Thread.sleep()` or blocking synchronization waits.
2. **NEVER** call `.get()` or `.join()` on `CompletableFuture`, `RedisFuture`, or reactive Mono/Flux.
3. **NEVER** perform synchronous network calls (HTTP requests, Redis `connection.sync()`, synchronous MongoDB queries).
4. **NEVER** perform synchronous file disk I/O during game ticks.

---

## Architectural Patterns

### 1. Write-Behind (Fire-and-Forget Mutations — 90% of operations)
When updating ratings, persisting session state, recording audit logs, or updating Redis caches:
- Update authoritative in-memory state (`PlayerData`, `Session`) immediately on the game tick.
- Dispatch persistence asynchronously via Lettuce async or Mongo Reactive:

```java
// Redis: Lettuce Async with timeout guard
redisCommands.hset("player:" + id, "rating", String.valueOf(rating))
    .orTimeout(500, TimeUnit.MILLISECONDS)
    .exceptionally(ex -> {
        Log.err("Failed to persist rating for @: @", id, ex.getMessage());
        return null;
    });

// MongoDB: Reactive Streams
mongoCollection.updateOne(Filters.eq("uuid", uuid), Updates.set("pvpRating", rating))
    .subscribe(new LoggingSubscriber<>("Update PvP rating"));
```

### 2. Read-Forward with UI Dispatch (Async Helper — 10% of operations)
When data is genuinely required from storage to render a UI or answer a command, use XCore's
injected `org.xcore.plugin.concurrent.Async` bean:
```java
// A blocking query runs on the bounded StorageExecutor (virtual threads behind a semaphore).
// The continuation runs on the main thread, and only while the same player is still online.
// Read entity fields on the game thread first: the query itself runs off it.
String uuid = player.uuid();
async.forPlayer(player,
        () -> statsRepository.findProfile(uuid),
        (p, profile) -> uiService.showProfileMenu(p, profile),
        (p, error) -> p.sendMessage("[scarlet]Failed to load profile."));

// An operation that is already async (reactive driver, CompletableFuture): hop only for the result.
async.onMain(find.resolvePlayerDataAsync(target), (data, error) -> {
    if (error != null) { /* log, tell the sender */ return; }
    // main thread
});

// Off-thread code that only has a game-state mutation to make:
async.main(() -> Call.sendMessage("..."));
```
`async.supply(task).thenMain(...)` is the fluent form for a query that is not tied to a player.

### Thread checks
`org.xcore.plugin.concurrent.GameThread` guards code that must run on the game thread:
`GameThread.require(site)` throws, `GameThread.report(site)` counts the violation and logs it once per
site so a production server keeps serving. XCore's tests run with `-Dxcore.strictThreads=true`,
which makes `report()` throw, so a regression fails the build. Without Arc every thread counts as
the game thread: a test proves a thread rule only if it calls `GameThread.setGameThreadOverride`.
In XCore, MongoDB is not read or written on the game thread at all, including at round end and
in menus; keep it that way.

### 3. Ingress & Security Handshakes
Security checks in `IngressCheck` (e.g. in `xcore-sentinel`) must evaluate in ≤ 50 nanoseconds in memory using local Trie/CIDR tables (`SubnetTable`). Never perform remote database lookups inside the connection handshake hook.
