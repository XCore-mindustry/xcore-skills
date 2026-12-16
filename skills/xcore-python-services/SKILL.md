---
name: xcore-python-services
description: Standards and testing procedures for Python services (the Discord bot and the metrics gateway in the xcore repository's `services/`). Use when modifying Python microservices, Redis stream consumers, or Prometheus exporters.
---

# XCore Python Services Guide

## Tooling & Environment
The services and the protocol share one uv workspace at the root of the xcore repository.
Always use `uv` for dependency management, testing, and linting:
```bash
uv sync --locked --all-packages --all-groups --all-extras   # at the repository root
uv run pytest
uv run ruff check .
uv run ruff format .
```

## Redis Streams Patterns
- Use consumer groups (`XREADGROUP`) with proper ACK handling:
  - Read from `xcore:evt:chat:message` or command queues.
  - Process message payload using strict `from_payload()` validation from `xcore_protocol.generated.*`.
  - Acknowledge (`XACK`) only after successful processing.

## Testing Standards
- All tests must use `pytest-asyncio` with `asyncio_mode = "auto"` (configured in `pyproject.toml`).
- Use `fakeredis` for Redis stream unit testing without requiring an external Redis container.
- The bot talks to MongoDB with pymongo's `AsyncMongoClient`. For MongoDB tests use the fakes in `services/discord-bot/tests/mongo_fakes.py` or async fixtures.
- Collections the bot shares with the plugin and the website follow the storage contract in `protocol/storage/`; the bot's stores are tested against its schemas and fixtures.

## Bot permissions
Who may use which bot command comes from the shared `permissions.toml` (`PERMISSIONS_CONFIG_PATH`): a role lists `discord.*` permissions next to its game nodes. Every command, button and case verb asks for one permission; don't add Discord role id settings for access.
