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
