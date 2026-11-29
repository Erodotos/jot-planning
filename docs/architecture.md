# Architecture

Written in the plan step (slice 1, accepted 2026-11-29). Keep it to what a new agent needs to
work safely.

## Components
| Component | Repo | Owns |
|---|---|---|
| API | [`jot-api`](https://github.com/Erodotos/jot-api) (Python 3.12, FastAPI) | all business rules, auth, permissions, the database schema and migrations, the Compose file |
| Web app | [`jot-web`](https://github.com/Erodotos/jot-web) (React + Vite, TypeScript) | UI, Markdown rendering and sanitising, the nginx config that serves the SPA and proxies `/api` |
| Database | Postgres 16 container | data; only the API connects to it |

## How they talk
Browser → nginx (one origin) → static SPA, or `/api/*` proxied to the API. The only contract is
[`openapi.yaml`](openapi.yaml) (summary in `api-contract.md`).

```mermaid
flowchart LR
  B[Browser] -->|HTTPS, one origin| N[nginx in jot-web image]
  N -->|static files| S[SPA bundle]
  N -->|/api/* JSON + session cookie| A[jot-api FastAPI]
  A -->|SQLAlchemy / asyncpg| P[(Postgres 16)]
```

Rules: the SPA never talks to the database or to anything but `/api`. The API never renders
HTML. Markdown is stored raw and rendered only in the SPA (ADR 0006).

## Data
`users`, `sessions`, `notes` in Postgres, written only by `jot-api`; details in
`specs/001-walking-skeleton/data-model.md`. Session tokens are stored hashed. Later slices add
shares, versions, notebooks, tags and a search index to the same database.

## Running and shipping
- **Local**: clone `jot-api` and `jot-web` side by side, then `docker compose up` in `jot-api`.
  The API container runs `alembic upgrade head` before starting. App at `http://localhost:8080`.
- **Dev loops**: `make run` in each repo (uvicorn with reload; Vite dev server proxying `/api`).
- **CI** (`make install lint test` in each repo): `jot-api` runs pytest integration tests against
  a Postgres service container and checks its generated OpenAPI matches `docs/openapi.yaml`;
  `jot-web` runs ESLint, `tsc` and Vitest, with types generated from `docs/openapi.yaml`.
- **Shipping**: not decided; slice 1 is local-only.
