---
description: "Tasks for slice 1: walking skeleton (accounts + notes)"
---

# Tasks: Walking Skeleton (Accounts + Notes)

**Input**: `specs/001-walking-skeleton/` (plan, spec, research, data-model, quickstart) and
`docs/openapi.yaml` (contract 1.0.0).

**Tests**: required. FR-021, SC-003, SC-006 and constitution I say each task ships with
behavior tests: API tests over HTTP against real Postgres, web tests through rendered components.

**Paths**: `jot-api/…` and `jot-web/…` are the two code repos (ADR 0001). Each task is meant to
be one PR of about 15 minutes' review.

**Contract pin**: each code repo has a `CONTRACT_REF` file holding the planning-repo commit SHA
whose `docs/openapi.yaml` it implements. CI reads the contract at that SHA, never at `main`.
Bumping it is a deliberate one-line PR.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel (different repo or files, no dependency on unfinished tasks)
- **[Story]**: US1–US4 from spec.md

---

## Phase 1: Setup (Shared Infrastructure)

- [x] T001 jot-api: add settings (`DATABASE_URL`, `APP_ORIGINS` as a comma-separated list,
  `COOKIE_SECURE`) via pydantic-settings in `jot-api/src/jot_api/config.py`, async SQLAlchemy
  engine/session in `jot-api/src/jot_api/db.py`, Alembic scaffold in `jot-api/alembic/` (empty
  first revision), pytest fixtures that create a fresh database per test session and run
  migrations in `jot-api/tests/conftest.py`, a Postgres 16 service in
  `jot-api/.github/workflows/ci.yml`, and the variables in `jot-api/.env.example`
  (`APP_ORIGINS=http://localhost:8080,http://localhost:5173`). Note for the reviewer: one PR
  on purpose, the parts are only useful together
- [x] T002 [P] jot-api: `jot-api/CONTRACT_REF` and a contract test in
  `jot-api/tests/contract/test_openapi.py` that compares the app's paths, methods and response
  status codes with `docs/openapi.yaml` from `Erodotos/jot-planning` at that SHA (CI checks it
  out into `../jot-planning`); routes not yet built are listed in an explicit, shrinking
  `PENDING` set so the test passes now and fails on drift
- [x] T003 [P] jot-web: `jot-web/CONTRACT_REF`; generate `jot-web/src/api/schema.d.ts` from
  `../jot-planning/docs/openapi.yaml` with openapi-typescript (`npm run gen:api`), a CI step
  that checks out the planning repo at `CONTRACT_REF` and fails if the generated file is stale,
  and a fetch client in `jot-web/src/api/client.ts` (same-origin credentials, JSON, parses the
  `Error` shape into a typed error)
- [x] T004 [P] jot-web: `jot-web/Dockerfile` (Node 22 build, nginx serve) and
  `jot-web/nginx.conf` (SPA fallback to `index.html`, proxy `/api/` to `http://api:8000`,
  pass `Host` and `Origin`)
- [x] T005 jot-api: `jot-api/Dockerfile` whose entrypoint runs `alembic upgrade head` then
  uvicorn, and `jot-api/compose.yaml` with `db` (Postgres 16, healthcheck, named volume),
  `api` (depends on healthy `db`) and `web` (build `../jot-web`, port 8080); dev-only defaults
  from `.env.example`; run instructions in `jot-api/README.md` (depends on T001, T004)

---

## Phase 2: Foundational (Blocking Prerequisites)

- [x] T006 jot-api: error handling and request guard in `jot-api/src/jot_api/errors.py` and
  `jot-api/src/jot_api/main.py`: every error uses the contract's `Error` shape; request
  validation errors become `422 validation_failed` with `fields`; POST/PUT/PATCH/DELETE without
  `Content-Type: application/json` or with an `Origin` not in `APP_ORIGINS` get
  `403 forbidden_origin` (ADR 0005); tests in `jot-api/tests/integration/test_errors.py`,
  including both dev origins accepted and a foreign origin rejected (depends on T001)
- [x] T007 [P] jot-web: the single Markdown render function in `jot-web/src/markdown/render.ts`
  (markdown-it with `html: false`, linkify, strikethrough, tables, task-lists plugin with
  disabled checkboxes, then DOMPurify) per ADR 0006, FR-016a, FR-017; tests in
  `jot-web/tests/render.test.ts` covering each GFM feature and an injection payload set
  (`<script>`, `onerror=`, `javascript:` links, `<iframe>`, SVG/`<img>` handlers, data URLs)
  for SC-006

**Checkpoint**: shared plumbing ready; US1 and the web render work can proceed.

---

## Phase 3: User Story 1 - Sign up, log in and log out (P1) 🎯 MVP

**Goal**: an identity and a revocable session. **Independent test**: spec US1 scenarios 1–6.

- [x] T008 [US1] jot-api: Alembic migration and models for `users` and `sessions` in
  `jot-api/src/jot_api/auth/models.py`, implementing data-model.md `users.id`, `users.email`,
  `users.password_hash`, `users.created_at`, `sessions.id`, `sessions.token_hash`,
  `sessions.user_id`, `sessions.created_at`, `sessions.last_used_at`, `sessions.revoked_at`;
  migration test that upgrade then downgrade then upgrade succeeds (depends on T001)
- [x] T009 [US1] jot-api: argon2id hashing in `jot-api/src/jot_api/auth/passwords.py`, session
  issuing (32-byte token, store SHA-256 as data-model.md `sessions.token_hash`, set
  `jot_session` cookie HttpOnly, SameSite=Lax, Secure per `COOKIE_SECURE`) in
  `jot-api/src/jot_api/auth/sessions.py`, and `POST /api/auth/signup` in
  `jot-api/src/jot_api/auth/routes.py` (email normalised per data-model.md `users.email`;
  password 8–256 chars; `409 email_taken`; signs the user in); tests in
  `jot-api/tests/integration/test_signup.py` for US1 scenarios 1–2, FR-001–FR-004, FR-006, and
  that the stored hash is not the password (depends on T006, T008)
- [x] T010 [US1] jot-api: `POST /api/auth/login` in `jot-api/src/jot_api/auth/routes.py`
  (identical `401 invalid_credentials` for unknown email and wrong password; email matched per
  data-model.md `users.email`; issues a new session); tests in
  `jot-api/tests/integration/test_login.py` for US1 scenarios 3–4, FR-005 (depends on T009)
- [x] T011 [US1] jot-api: `current_user` dependency in `jot-api/src/jot_api/auth/deps.py`
  applying the session validity rule in data-model.md (`sessions.revoked_at`,
  `sessions.last_used_at` + 7 d, `sessions.created_at` + 30 d) and updating
  `sessions.last_used_at`; `GET /api/me` and `POST /api/auth/logout` (revokes the current
  session only, clears the cookie); tests in `jot-api/tests/integration/test_sessions.py` for
  US1 scenarios 5–6, FR-007–FR-010: logout revocation, a second session surviving logout,
  idle and absolute expiry (clock controlled in tests), unauthenticated `401` (depends on T010)
- [x] T012 [P] [US1] jot-web: sign-up and login pages in `jot-web/src/auth/`, a route guard
  that calls `GET /api/me` and redirects to login on `401`, a header showing the signed-in
  email with a Log out button (exposes an `onBeforeLogout` hook the editor can veto), field-level
  messages from `validation_failed`, the generic login error and the `email_taken` message;
  React Router setup in `jot-web/src/App.tsx`; component tests in `jot-web/tests/auth.test.tsx`
  with a mocked client (depends on T003)

**Checkpoint**: a user can sign up, log in, see their email and log out.

---

## Phase 4: User Story 2 - Write and list my notes (P1)

**Goal**: create notes with live preview and see them listed. **Independent test**: spec US2.

- [x] T013 [US2] jot-api: Alembic migration and model for `notes` in
  `jot-api/src/jot_api/notes/models.py` implementing data-model.md `notes.id`,
  `notes.owner_id`, `notes.title`, `notes.body`, `notes.version`, `notes.created_at`,
  `notes.updated_at` and the `(owner_id, updated_at desc)` index; `POST /api/notes`
  (version 1; rejects a note whose trimmed title and body are both empty) and `GET /api/notes`
  (caller's notes only, `updated_at desc, id desc`) in `jot-api/src/jot_api/notes/routes.py`;
  tests in `jot-api/tests/integration/test_notes_create_list.py` for US2 scenarios 1, 4, 5,
  FR-011–FR-013, length limits, and that another user's notes never appear (depends on T011)
- [x] T014 [US2] jot-web: note list page with empty state in `jot-web/src/notes/NoteList.tsx`
  (title or "Untitled", last-edited time, newest first as returned, "New note" action);
  component tests in `jot-web/tests/note-list.test.tsx` for US2 scenarios 4–5 (depends on
  T003, T012)
- [x] T015 [US2] jot-web: editor in `jot-web/src/notes/NoteEditor.tsx` (title and body inputs,
  live preview through `render.ts`, Save button and Ctrl/Cmd+S, client-side length limits);
  unsaved-changes guard covering in-app navigation (router blocker), closing the tab
  (`beforeunload`) and Log out (vetoes through T012's `onBeforeLogout`); component tests in
  `jot-web/tests/note-editor.test.tsx` for US2 scenarios 1–3, FR-015a, FR-016, and SC-002 with
  a 10,000-character body (depends on T007, T014)

---

## Phase 5: User Story 3 - View and edit a note (P1)

**Goal**: read and edit one note; version increments. **Independent test**: spec US3.

- [x] T016 [US3] jot-api: `GET /api/notes/{id}` and `PUT /api/notes/{id}` in
  `jot-api/src/jot_api/notes/routes.py`: `PUT` requires `version` but does not compare it
  (FR-019), sets data-model.md `notes.version` to stored + 1 and refreshes `notes.updated_at`,
  and enforces the same limits on data-model.md `notes.title` and `notes.body` as create;
  missing note, another user's note and a malformed id all return the same `404 not_found`;
  tests in `jot-api/tests/integration/test_notes_access.py` for US3 scenarios 1–3, FR-014,
  FR-015, FR-018, length limits on `PUT`, and a no-change save still incrementing (depends
  on T013)
- [x] T017 [US3] jot-web: note page in `jot-web/src/notes/NotePage.tsx` showing title, body
  rendered only through `render.ts` (FR-017), version and last-edited time, opening the editor
  for changes (sends the loaded `version`), and a not-found page for `404`; component tests in
  `jot-web/tests/note-page.test.tsx` (depends on T015)

**Checkpoint**: Stories 1–3 work end to end against a running API.

---

## Phase 6: User Story 4 - Run the whole app with one command (P2)

**Goal**: one `docker compose up`. **Independent test**: spec US4 and `quickstart.md`.

- [x] T018 [US4] jot-api: compose smoke test `jot-api/scripts/smoke.sh` and CI job in
  `jot-api/.github/workflows/compose.yml` that checks out `jot-web` beside `jot-api`, runs
  `docker compose up -d --build`, then over `http://localhost:8080` signs up, creates and
  edits a note, checks `GET /api/notes` and that a logged-out cookie gets `401`; restarts the
  stack and checks data survived and no migration re-ran (US4 scenarios 1–2, FR-020, SC-005)
  (depends on T005, T016, T017)

---

## Phase 7: Polish

- [x] T019 jot-api: remove the emptied `PENDING` set from `jot-api/tests/contract/test_openapi.py`
  so every contract path is required (depends on T016)
- [x] T020 [P] jot-web: run and develop instructions in `jot-web/README.md` (dev server proxy,
  `gen:api`, `CONTRACT_REF` bump) (depends on T003)

---

## Dependencies

```text
T001 ─┬─ T005 ──────────────────────────────────────── T018
      ├─ T006 ─┐                                        ▲
      └─ T008 ─┴─ T009 ─ T010 ─ T011 ─ T013 ─ T016 ─────┤── T019
T002 (independent)                                      │
T004 ─── T005                                           │
T003 ─┬─ T012 ─ T014 ─ T015 ─ T017 ─────────────────────┘
      └─ T020
T007 ─────────────────── T015
```

- Story order: US1 → US2 → US3 (each builds on the previous API work); US4 needs all three.
- API and web chains run side by side; the web uses a mocked client until the API lands.

## Parallel examples

- At the start: T001, T002, T003, T004, T007 together (two repos, no shared files).
- During US1: T012 (web) alongside T009–T011 (API).
- During US2/US3: T014, T015 (web) alongside T013, T016 (API).

With `parallel_cap: 3` in `kit.yml`, run at most three at once.

## Implementation strategy

1. **MVP**: Phases 1–3. Sign up, log in, log out, proven by tests.
2. Add US2, then US3: notes on top of a working session.
3. US4 smoke test closes the slice: the `product.md` "one command" promise holds in CI.

## Follow-ups added during the slice (all done)

- [x] T003a jot-web: move to contract 1.1.0 (jot-web#17)
- [x] T004a jot-web: nginx security headers (jot-web#15)
- [x] T006a jot-api: move to contract 1.1.0, 500 returns `internal_error` (jot-api#21)
- [x] T017 also added list-item links to `/notes/{id}` (jot-web#9, planner comment)
