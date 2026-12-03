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
- **Local**: clone `jot-api` and `jot-web` side by side (or set `JOT_WEB_DIR`), then
  `docker compose up --build` in `jot-api`. The API container runs `alembic upgrade head` before
  starting. App at `http://localhost:8080`; Postgres is not published to the host.
- **Dev loops**: `make run` in each repo (uvicorn with reload; Vite dev server proxying `/api`).
- **CI**: one required job, `check`, per repo. Each repo pins the contract with `CONTRACT_REF`
  (a planning-repo SHA; now contract 1.1.0).
  - `jot-api`: ruff, mypy, pytest against a Postgres service; a drift test fails unless every
    contract operation is served with exactly its status codes; then a compose smoke test
    (`scripts/smoke.sh`) builds the full stack with jot-web's latest `main`, runs the user flow
    and checks data survives a restart.
  - `jot-web`: Prettier, ESLint, `tsc`, Vitest; regenerates `src/api/schema.d.ts` at
    `CONTRACT_REF` and fails if it changed; builds the Docker image and checks nginx headers.
- **Shipping**: not decided; slice 1 is local-only.

## Security boundaries (slice 1)
- Sessions: 32-byte random token in the `jot_session` cookie (HttpOnly, SameSite=Lax, Secure
  outside local), only its SHA-256 stored; 7-day idle and 30-day absolute limits; logout revokes
  the current session. Passwords hashed with argon2id; failed logins look identical.
- Writes: every `POST/PUT/PATCH/DELETE` needs `Content-Type: application/json` and an `Origin` in
  `APP_ORIGINS`, else `403 forbidden_origin`.
- Notes: every query filters by owner; another user's, missing and malformed ids give one `404`.
- Browser: Markdown is rendered only through `src/markdown/render.ts` (DOMPurify); nginx sets
  CSP (`script-src 'self'`, `frame-ancestors 'none'`), `nosniff`, `no-referrer`, `DENY`.
