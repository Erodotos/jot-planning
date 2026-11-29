# Decisions

Product-wide decisions. Decisions that affect only one code repo live in that repo's
`docs/decisions/`. Read this index before proposing anything architectural.

| ADR | Title | Status | Date |
|---|---|---|---|
| [0001](0001-use-two-repos-api-and-web.md) | Use two repos, jot-api and jot-web, joined only by the OpenAPI contract | Accepted | 2026-11-29 |
| [0002](0002-use-python-fastapi-for-the-api.md) | Use Python 3.12 with FastAPI, SQLAlchemy 2 and Alembic for the API | Accepted | 2026-11-29 |
| [0003](0003-use-react-vite-for-the-web-app.md) | Use React 19, Vite and TypeScript for the web app | Accepted | 2026-11-29 |
| [0004](0004-use-postgres-everywhere.md) | Use Postgres 16 everywhere, with no SQLite support | Accepted | 2026-11-29 |
| [0005](0005-use-server-side-sessions-in-a-cookie.md) | Use server-side sessions in an HttpOnly cookie, served from one origin | Accepted | 2026-11-29 |
| [0006](0006-render-markdown-in-the-browser.md) | Store raw Markdown and render it only in the browser, sanitised | Accepted | 2026-11-29 |

Statuses: **Proposed** (written, waiting for the owner) → **Accepted** (must be followed) →
**Superseded by NNNN** (kept for history). Accepted ADRs are never edited.
Template: [0000-template.md](0000-template.md).
