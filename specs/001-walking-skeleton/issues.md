# Issues: slice 1 (created 2026-11-29)

One row per issue, one PR each, approved by the owner and created in this order. Dependencies
are native GitHub issue dependencies (cross-repo included) and are also listed in each body. All rows get `kind:task` and `slice:1`; rows with
blockers also get `blocked` until those close.

| # | Tasks | Repo | Title | Blocked by | Labels |
|---|---|---|---|---|---|
| [jot-api#2](https://github.com/Erodotos/jot-api/issues/2) | T001 | jot-api | [T001] Add settings, database, Alembic and Postgres test harness | — | kind:task, slice:1, ready-for-agent |
| [jot-api#3](https://github.com/Erodotos/jot-api/issues/3) | T002 | jot-api | [T002] Pin the contract and add the OpenAPI drift test | — | kind:task, slice:1, ready-for-agent |
| [jot-web#2](https://github.com/Erodotos/jot-web/issues/2) | T003 | jot-web | [T003] Pin the contract, generate API types and add the fetch client | — | kind:task, slice:1, ready-for-agent |
| [jot-web#3](https://github.com/Erodotos/jot-web/issues/3) | T004 | jot-web | [T004] Add Dockerfile and nginx config (SPA + /api proxy) | — | kind:task, slice:1, ready-for-agent |
| [jot-web#4](https://github.com/Erodotos/jot-web/issues/4) | T007 | jot-web | [T007] Add the sanitised Markdown render function | — | kind:task, slice:1, ready-for-agent |
| [jot-api#4](https://github.com/Erodotos/jot-api/issues/4) | T005 | jot-api | [T005] Add Dockerfile and compose.yaml with migrations on start | [jot-api#2](https://github.com/Erodotos/jot-api/issues/2), [jot-web#3](https://github.com/Erodotos/jot-web/issues/3) | kind:task, slice:1, blocked |
| [jot-api#5](https://github.com/Erodotos/jot-api/issues/5) | T006 | jot-api | [T006] Add contract error shape and Origin/JSON request guard | [jot-api#2](https://github.com/Erodotos/jot-api/issues/2) | kind:task, slice:1, blocked |
| [jot-api#6](https://github.com/Erodotos/jot-api/issues/6) | T008 | jot-api | [T008] Add users and sessions tables | [jot-api#2](https://github.com/Erodotos/jot-api/issues/2) | kind:task, slice:1, blocked |
| [jot-api#7](https://github.com/Erodotos/jot-api/issues/7) | T009 | jot-api | [T009] Add password hashing, session issuing and sign-up | [jot-api#5](https://github.com/Erodotos/jot-api/issues/5), [jot-api#6](https://github.com/Erodotos/jot-api/issues/6) | kind:task, slice:1, blocked |
| [jot-api#8](https://github.com/Erodotos/jot-api/issues/8) | T010 | jot-api | [T010] Add login | [jot-api#7](https://github.com/Erodotos/jot-api/issues/7) | kind:task, slice:1, blocked |
| [jot-api#9](https://github.com/Erodotos/jot-api/issues/9) | T011 | jot-api | [T011] Add session checks, GET /me and logout | [jot-api#8](https://github.com/Erodotos/jot-api/issues/8) | kind:task, slice:1, blocked |
| [jot-web#5](https://github.com/Erodotos/jot-web/issues/5) | T012 | jot-web | [T012] Add sign-up, login, route guard and logout | [jot-web#2](https://github.com/Erodotos/jot-web/issues/2) | kind:task, slice:1, blocked |
| [jot-web#6](https://github.com/Erodotos/jot-web/issues/6) | T020 | jot-web | [T020] Document running and developing jot-web | [jot-web#2](https://github.com/Erodotos/jot-web/issues/2) | kind:task, slice:1, blocked |
| [jot-api#10](https://github.com/Erodotos/jot-api/issues/10) | T013 | jot-api | [T013] Add notes table, create and list | [jot-api#9](https://github.com/Erodotos/jot-api/issues/9) | kind:task, slice:1, blocked |
| [jot-web#7](https://github.com/Erodotos/jot-web/issues/7) | T014 | jot-web | [T014] Add the note list page | [jot-web#5](https://github.com/Erodotos/jot-web/issues/5) | kind:task, slice:1, blocked |
| [jot-web#8](https://github.com/Erodotos/jot-web/issues/8) | T015 | jot-web | [T015] Add the note editor with live preview and unsaved-changes guard | [jot-web#4](https://github.com/Erodotos/jot-web/issues/4), [jot-web#7](https://github.com/Erodotos/jot-web/issues/7) | kind:task, slice:1, blocked |
| [jot-api#11](https://github.com/Erodotos/jot-api/issues/11) | T016 | jot-api | [T016] Add get and save note with version increment and 404 rule | [jot-api#10](https://github.com/Erodotos/jot-api/issues/10) | kind:task, slice:1, blocked |
| [jot-web#9](https://github.com/Erodotos/jot-web/issues/9) | T017 | jot-web | [T017] Add the note page and not-found page | [jot-web#8](https://github.com/Erodotos/jot-web/issues/8) | kind:task, slice:1, blocked |
| [jot-api#12](https://github.com/Erodotos/jot-api/issues/12) | T019 | jot-api | [T019] Require every contract path in the drift test | [jot-api#11](https://github.com/Erodotos/jot-api/issues/11) | kind:task, slice:1, blocked |
| [jot-api#13](https://github.com/Erodotos/jot-api/issues/13) | T018 | jot-api | [T018] Add the compose smoke test in CI | [jot-api#4](https://github.com/Erodotos/jot-api/issues/4), [jot-api#11](https://github.com/Erodotos/jot-api/issues/11), [jot-web#9](https://github.com/Erodotos/jot-web/issues/9) | kind:task, slice:1, blocked |

Totals: jot-api 11, jot-web 9. Labeled `ready-for-agent`: the first five. The rest get it as their blockers close.
