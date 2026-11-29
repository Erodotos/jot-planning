# Research: Walking Skeleton

Each decision below is either an ADR (Proposed, `docs/decisions/`) or a line in
`docs/decision-log.md`. Owner-chosen on 2026-11-29: FastAPI backend, React + Vite frontend, two
repos.

## R1. Repo layout — ADR 0001
- **Decision**: two repos, `jot-api` and `jot-web`, talking only through `docs/openapi.yaml`.
  `jot-api` holds the Compose file; it builds `jot-web` from a sibling checkout (`../jot-web`).
- **Rationale**: matches constitution II (contract first) and the kit's one-repo-per-part model.
- **Alternatives**: monorepo (simpler setup, boundary enforced only by review); publishing the
  web image to a registry (cleaner, but more CI work than slice 1 needs — revisit later).

## R2. API stack — ADR 0002
- **Decision**: Python 3.12, FastAPI, SQLAlchemy 2 (async, asyncpg), Alembic, Pydantic v2,
  argon2-cffi, pytest + httpx; uv for dependencies, ruff for lint and format, mypy.
- **Rationale**: owner choice; Alembic gives reliable automatic migrations; FastAPI emits
  OpenAPI, so drift from the contract can be checked in CI.
- **Alternatives**: TypeScript + Fastify (shared types with the SPA); Go + chi.

## R3. Web stack — ADR 0003
- **Decision**: React 19, Vite, TypeScript (strict), React Router, TanStack Query,
  markdown-it (`html: false`, linkify, task-lists plugin) + DOMPurify; Vitest + Testing
  Library; ESLint + Prettier. Types generated from `docs/openapi.yaml` with `openapi-typescript`.
- **Rationale**: owner choice; generated types keep the SPA honest to the contract.
- **Alternatives**: Svelte, Vue.

## R4. Database — ADR 0004
- **Decision**: Postgres 16 everywhere (Compose, CI, tests). No SQLite.
- **Rationale**: `product.md` allows "Postgres, or SQLite for local work". Supporting both doubles
  the test matrix and full-text search differs completely (`tsvector` vs FTS5); Compose makes
  Postgres free locally.
- **Alternatives**: Postgres + SQLite for local runs; SQLite only.

## R5. Sessions and CSRF — ADR 0005
- **Decision**: opaque random 32-byte token in an `HttpOnly`, `SameSite=Lax` cookie (`Secure`
  outside local dev). Server stores only its SHA-256 hash in a `sessions` table with idle (7 d)
  and absolute (30 d) expiry and `revoked_at`. SPA and API are served from one origin (nginx in
  `jot-web` proxies `/api`), so no CORS. State-changing requests must send JSON and an `Origin`
  matching the app's origin.
- **Rationale**: server-side revocation (FR-008) rules out stateless JWTs; same origin keeps
  cookies simple.
- **Alternatives**: signed JWT cookie with a deny-list; CSRF token pattern.

## R6. Markdown rendering — ADR 0006
- **Decision**: the API stores and returns raw Markdown only. The SPA renders it (preview and
  view) with one shared render function: markdown-it with raw HTML disabled, then DOMPurify.
- **Rationale**: live preview must run in the browser; one renderer means preview equals view.
- **Alternatives**: server returns sanitised HTML too (two renderers that can disagree).

## Small choices (decision log)
- UUIDv4 note and user ids; malformed ids return `404`.
- Emails stored trimmed and lower-cased; unique index on the stored value.
- Error body shape `{"error": {"code", "message", "fields"?}}`.
- `PUT /api/notes/{id}` requires `version` now, unchecked until slice 3 (no breaking change later).
- No browser end-to-end tests in slice 1 CI; API integration tests + web component tests only.
- `kit.yml` profile stays `generic`.
