# API contract

The single agreement between components. Only the planner changes it, with the owner's approval.
Source of truth: [`openapi.yaml`](openapi.yaml). This page is the summary.

## Version
1.0.0 (slice 1, accepted 2026-11-29)

## Rules for every endpoint
- Base path `/api`, JSON in and out, UTF-8. Times are ISO 8601 UTC.
- Auth: `jot_session` cookie (HttpOnly, SameSite=Lax, Secure outside local dev). Every endpoint
  except signup and login returns `401 unauthenticated` without a valid session.
- State-changing requests (`POST`, `PUT`) must have `Content-Type: application/json` and an
  `Origin` equal to the app origin, else `403 forbidden_origin`.
- A note the caller cannot see, a missing note and a malformed id all return `404 not_found`.
- Errors: `{"error": {"code", "message", "fields"?}}`.

## Endpoints / interfaces
| Name | Request | Response | Errors | Used by |
|---|---|---|---|---|
| `POST /auth/signup` | `{email, password}` | `201 User` + cookie | 409 email_taken, 422 | web |
| `POST /auth/login` | `{email, password}` | `200 User` + cookie | 401 invalid_credentials, 422 | web |
| `POST /auth/logout` | — | `204`, cookie cleared; this session only | 401 | web |
| `GET /me` | — | `200 User` | 401 | web |
| `GET /notes` | — | `200 {items: NoteSummary[]}`, `updated_at` desc | 401 | web |
| `POST /notes` | `{title, body}` | `201 Note` (version 1) | 401, 422 | web |
| `GET /notes/{id}` | — | `200 Note` | 401, 404 | web |
| `PUT /notes/{id}` | `{title, body, version}` | `200 Note` (version +1) | 401, 404, 422 | web |

`Note` = `{id, title, body, version, created_at, updated_at}`; `body` is raw Markdown.
`version` in `PUT` is required now and checked from slice 3 (`409` with the latest note).

## Change log
| Date | Change | ADR |
|---|---|---|
| 2026-11-29 | 1.0.0: auth and own-notes endpoints for slice 1 | 0001, 0005, 0006 |
