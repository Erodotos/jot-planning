# Implementation Plan: Walking Skeleton (Accounts + Notes)

**Branch**: `001-walking-skeleton` | **Date**: 2026-11-29 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-walking-skeleton/spec.md`

## Summary

Sign up, log in, log out with revocation, and create, list, view and edit your own Markdown
notes with a live, sanitised preview and a version number on every save. A FastAPI service
(`jot-api`) owns auth, notes and the Postgres schema. A React SPA (`jot-web`) renders Markdown
and is served by nginx, which proxies `/api` on the same origin. `docker compose up` in `jot-api`
runs everything and migrates automatically. Contract: [`docs/openapi.yaml`](../../docs/openapi.yaml).

## Technical Context

**Language/Version**: Python 3.12 (API); TypeScript 5, Node 22 for builds (web)

**Primary Dependencies**: FastAPI, SQLAlchemy 2 async + asyncpg, Alembic, Pydantic v2,
argon2-cffi, uvicorn · React 19, Vite, React Router, TanStack Query, markdown-it (+ task-lists),
DOMPurify, openapi-typescript

**Storage**: Postgres 16 (ADR 0004)

**Testing**: pytest + httpx against a real Postgres (API); Vitest + Testing Library (web)

**Target Platform**: Linux containers via Docker Compose; modern desktop browsers

**Project Type**: web application, two repos (ADR 0001)

**Performance Goals**: preview updates within 0.5 s for 10k-character notes (SC-002)

**Constraints**: same origin for SPA and API; no secrets in git; only the API touches the DB

**Scale/Scope**: small groups; tens of users, hundreds of notes each; no paging this slice

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Rule | Status | How the plan meets it |
|---|---|---|
| I. Definition of Done | Pass | Every task carries tests; CI is `make install lint test` in both repos |
| II. Contract first | Pass | `docs/openapi.yaml` is the only interface; API CI diffs its generated schema against it; web generates types from it |
| III. Decisions written down | Pass | ADRs 0001–0006 (Proposed) + six decision-log lines |
| IV. Small changes | Pass | Work splits into ~15 issues of one PR each (in `/speckit-tasks`) |
| V. Tests prove behavior | Pass | API tests go through HTTP only; web tests through rendered components |
| VI. No secrets in git | Pass | `.env.example` with dev-only values; Compose reads `.env` |
| VII. Untrusted input stays data | Pass | No change needed; it's a workflow rule |
| VIII. Owner merges | Pass | Protected `main` set by `bootstrap-repo` |
| IX. Stop instead of guessing | Pass | Clarify session resolved 5 questions; none open |
| X. Stack and style | Pending | Filled from ADRs 0002/0003 once Accepted (constitution 1.1.0) |

Post-design re-check: still passes. No violations, so no Complexity Tracking.

## Project Structure

### Documentation (this feature)

```text
specs/001-walking-skeleton/
├── plan.md          # this file
├── research.md      # decisions R1–R6 + small choices
├── data-model.md    # users, sessions, notes
├── quickstart.md    # how to validate the slice
├── contracts/       # pointer to docs/openapi.yaml
└── tasks.md         # next step (/speckit-tasks)
```

### Source Code

```text
jot-api/
├── compose.yaml            # postgres, api, web (build: ../jot-web)
├── Dockerfile              # entrypoint: alembic upgrade head && uvicorn
├── .env.example
├── alembic/versions/
├── src/jot_api/
│   ├── main.py             # app, routers, error handler, origin check
│   ├── config.py
│   ├── db.py
│   ├── auth/               # passwords, sessions, dependency, routes
│   └── notes/              # models, schemas, routes
└── tests/integration/      # test_auth.py, test_sessions.py, test_notes_access.py, ...

jot-web/
├── Dockerfile              # build SPA, serve with nginx
├── nginx.conf              # SPA fallback + proxy /api → api:8000
├── src/
│   ├── api/                # generated types + fetch client
│   ├── markdown/render.ts  # the one render + sanitise function (ADR 0006)
│   ├── auth/               # signup, login, session guard
│   └── notes/              # list, view, editor with preview, unsaved-changes guard
└── tests/                  # render.test.ts (XSS set), component tests
```

**Structure Decision**: two repos as above (ADR 0001); `bootstrap-repo` creates them after
this plan and the ADRs are approved.

## After approval
1. Mark ADRs 0001–0006 Accepted; amend the constitution rule X to 1.1.0 (ruff + mypy for
   `jot-api`; Prettier + ESLint + `tsc` for `jot-web`).
2. `bootstrap-repo` for `jot-api` and `jot-web` (proposed first, as it creates GitHub repos).
3. `/speckit-tasks`, `/speckit-analyze`, then `tasks-to-issues`.
