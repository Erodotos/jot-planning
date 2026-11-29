# Issues: slice 1 (draft, waiting for owner approval)

One row per issue, one PR each. `Blocked by` uses row numbers; real issue numbers replace them
when the issues are created, in this order. All rows get `kind:task` and `slice:1`; rows with
blockers also get `blocked` until those close.

| # | Tasks | Repo | Title | Blocked by | Labels |
|---|---|---|---|---|---|
| 1 | T001 | jot-api | [T001] Add settings, database, Alembic and Postgres test harness | — | kind:task, slice:1 |
| 2 | T002 | jot-api | [T002] Pin the contract and add the OpenAPI drift test | — | kind:task, slice:1 |
| 3 | T003 | jot-web | [T003] Pin the contract, generate API types and add the fetch client | — | kind:task, slice:1 |
| 4 | T004 | jot-web | [T004] Add Dockerfile and nginx config (SPA + /api proxy) | — | kind:task, slice:1 |
| 5 | T007 | jot-web | [T007] Add the sanitised Markdown render function | — | kind:task, slice:1 |
| 6 | T005 | jot-api | [T005] Add Dockerfile and compose.yaml with migrations on start | 1, 4 | kind:task, slice:1, blocked |
| 7 | T006 | jot-api | [T006] Add contract error shape and Origin/JSON request guard | 1 | kind:task, slice:1, blocked |
| 8 | T008 | jot-api | [T008] Add users and sessions tables | 1 | kind:task, slice:1, blocked |
| 9 | T009 | jot-api | [T009] Add password hashing, session issuing and sign-up | 7, 8 | kind:task, slice:1, blocked |
| 10 | T010 | jot-api | [T010] Add login | 9 | kind:task, slice:1, blocked |
| 11 | T011 | jot-api | [T011] Add session checks, GET /me and logout | 10 | kind:task, slice:1, blocked |
| 12 | T012 | jot-web | [T012] Add sign-up, login, route guard and logout | 3 | kind:task, slice:1, blocked |
| 13 | T020 | jot-web | [T020] Document running and developing jot-web | 3 | kind:task, slice:1, blocked |
| 14 | T013 | jot-api | [T013] Add notes table, create and list | 11 | kind:task, slice:1, blocked |
| 15 | T014 | jot-web | [T014] Add the note list page | 12 | kind:task, slice:1, blocked |
| 16 | T015 | jot-web | [T015] Add the note editor with live preview and unsaved-changes guard | 5, 15 | kind:task, slice:1, blocked |
| 17 | T016 | jot-api | [T016] Add get and save note with version increment and 404 rule | 14 | kind:task, slice:1, blocked |
| 18 | T017 | jot-web | [T017] Add the note page and not-found page | 16 | kind:task, slice:1, blocked |
| 19 | T019 | jot-api | [T019] Require every contract path in the drift test | 17 | kind:task, slice:1, blocked |
| 20 | T018 | jot-api | [T018] Add the compose smoke test in CI | 6, 17, 18 | kind:task, slice:1, blocked |

Totals: jot-api 11, jot-web 9. Startable at once: rows 1–5.
