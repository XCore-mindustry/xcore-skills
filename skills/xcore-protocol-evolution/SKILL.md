---
name: xcore-protocol-evolution
description: Workflow for modifying, generating, and verifying cross-service protocol contracts in the xcore repository's `protocol/`, the XCore plugin, the Discord bot, the metrics gateway and the website. Use whenever adding or updating events, commands, or telemetry models.
---

# XCore Protocol Evolution Workflow

The protocol lives in `protocol/` of the [xcore](https://github.com/XCore-mindustry/xcore) monorepo and is the canonical Single Source of Truth for communication between Mindustry servers, the Discord bot, the metrics gateway, the map renderer and the website. Inside the monorepo every consumer builds against the protocol in the same commit.

## Order of Operations (MANDATORY)

1. **Modify Schema Specs (`protocol/spec/`)**:
   - Locate the target family in `protocol/spec/messages/`: `cases`, `chat`, `discord`, `identity`, `maps`, `moderation`, `rating`, `security`, `sentinel`, `server`, `telemetry`. Routes are in `spec/routes/`, shared types in `spec/shared/types/`.
   - Use strict `camelCase` for all property names.
   - Maintain backward compatibility where required; prefer additive optional fields. See `protocol/docs/policies/compatibility.md` and `versioning.md`.

2. **Update Fixtures (`protocol/fixtures/`)**:
   - Add/update JSON fixtures in `fixtures/<family>/valid/` and `invalid/`.

3. **Run Code Generation** (from `protocol/`):
   ```bash
   uv run python -m generators generate
   uv run python scripts/generate-dashboard.py   # rebuilds PROTOCOL_SURFACE.md
   ```

4. **Verify Generation & Compatibility Tests** (what CI runs, from `protocol/`):
   ```bash
   uv run python scripts/validate-generation.py
   uv run python scripts/validate-generated-models.py
   uv run pytest
   (cd .. && ./gradlew :protocol:test)
   ```
   Then commit the spec, the fixtures and every generated file, new ones included
   (`git status --short -- .` lists them). CI regenerates and runs `git diff --exit-code -- .`
   on the committed tree, so any generated output left uncommitted fails there.

5. **Version and changelog**: bump `version` in `protocol/pyproject.toml` (Java and Python share it) and add an entry to `protocol/CHANGELOG.md`; a breaking change says which side must be upgraded first. A release is the tag `protocol/vX.Y.Z`.

6. **Update Consumers**:
   - XCore plugin: generated Java records (`org.xcore.protocol.generated.*`).
   - Discord bot: generated Python dataclasses (`xcore_protocol.generated.*`).
   - Metrics gateway: generated telemetry snapshot decoders.
   - Website: generated TypeScript types in `protocol/typescript/`.
   - **NEVER** redefine protocol DTOs locally in consumers!

## MongoDB is not the protocol

Collections shared by the plugin, the bot and the website are described separately in `protocol/storage/` (schemas, fixtures, migration and merge cases, `INVENTORY.md`). A change there needs no protocol release, but every component that uses the collection tests against it: run `uv run pytest storage` from `protocol/` and the affected components' tests.
