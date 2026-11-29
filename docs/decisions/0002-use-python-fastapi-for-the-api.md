# 0002: Use Python 3.12 with FastAPI, SQLAlchemy 2 and Alembic for the API

Status: Accepted (2026-11-29)

## Context
The API owns auth, permissions, conflicts, history, search and live updates. It needs reliable
automatic migrations, async I/O for SSE/WebSocket later, and strong integration testing.

## Options
- A. Python 3.12, FastAPI, SQLAlchemy 2 (async, asyncpg), Alembic, Pydantic v2, pytest + httpx.
  Mature migrations and testing; generates OpenAPI; a second language beside the SPA.
- B. TypeScript, Fastify, Kysely, Vitest. One language with the SPA; weaker migration tooling.
- C. Go, chi, sqlc, goose. Fast, single binary; more code per endpoint.

## Decision
A (owner choice). Tooling: uv for dependencies, ruff for lint and format, mypy, argon2-cffi
(argon2id) for passwords, uvicorn as the server.

## Consequences
- Constitution rule X for `jot-api`: `ruff format`, `ruff check` and `mypy` clean in CI.
- The API's generated OpenAPI is compared with `docs/openapi.yaml` in CI.
