# Decision log

Small, easy-to-reverse choices. One line each. Anything bigger is an ADR.

| Date | Decision | Reason | Where |
|---|---|---|---|
| 2026-11-29 | UUIDv4 ids for users and notes; malformed ids return 404 | unguessable, supports the 404 rule | jot-api |
| 2026-11-29 | Emails stored trimmed and lower-cased, unique | case-insensitive uniqueness (FR-002) | jot-api |
| 2026-11-29 | Error body `{"error": {code, message, fields?}}` | one shape for the SPA to handle | openapi.yaml |
| 2026-11-29 | `PUT /notes/{id}` requires `version` from slice 1, unchecked until slice 3 | no breaking change when 409 arrives | openapi.yaml |
| 2026-11-29 | No browser e2e tests in slice 1 CI | API integration + web component tests cover the spec | jot-web |
| 2026-11-29 | `kit.yml` profile stays `generic` | no profile-specific need yet | kit.yml |
| 2026-11-29 | Code repos pin the contract with a `CONTRACT_REF` file (planning-repo SHA) | contract edits don't turn every open PR red; bumps are deliberate | jot-api, jot-web |
| 2026-11-29 | `APP_ORIGINS` is a list (Compose `:8080` and Vite dev `:5173`) | dev server forwards its own Origin | jot-api |
| 2026-11-29 | jot-web pins openapi-typescript 7.13.0 and overrides its TypeScript ^5 peer to the repo's TypeScript 6 | generator works on TS 6 and output matches; revisit when it declares TS 6 support | jot-web package.json (PR #11) |
| 2026-12-03 | Constraint and index names follow a fixed convention (`pk_`, `uq_`, `ix_`, `fk_`, `ck_`) | predictable Alembic migrations | jot-api db.py (PR #16) |
| 2026-12-03 | DB check constraints: email = lower(btrim(email)); token_hash is 32 bytes | defence in depth for FR-002 and token storage | jot-api migration 0002 |
| 2026-12-03 | `jot_session` cookie is persistent, Max-Age 30 days; the server decides validity | idle and absolute limits (FR-007) work across browser restarts | jot-api (PR #19) |
| 2026-12-03 | 405 responses use code `method_not_allowed`, outside the contract enum | framework-level, never raised by routes | jot-api errors.py |
