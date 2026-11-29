# Quickstart: validate slice 1

## Prerequisites
Docker with Compose v2; `jot-api` and `jot-web` cloned side by side.

## Run
```sh
cd jot-api && docker compose up --build
```
Expected: Postgres becomes healthy, the API logs that migrations ran, the app answers at
`http://localhost:8080`. Running it again on the same volume applies no migrations and keeps data.

## Automated checks
- `make test` in `jot-api`: integration tests for every auth, logout-revocation and own-notes
  scenario (spec Stories 1 and 3, FR-021), against a real Postgres.
- `make test` in `jot-web`: component tests, including the injection payload set for SC-006.

## Manual walk-through (two browsers, A and B)
1. A: sign up as `ana@example.com` → lands on an empty note list.
2. A: create a note with a table, a task list and `<script>alert(1)</script>` → the preview
   renders the table and checkboxes as you type, and no alert ever fires.
3. A: save → version 1, top of the list. Edit and save → version 2, still on top.
4. B: sign up as `ben@example.com`; open A's note URL → "not found". B's list is empty.
5. A: sign in a second time in a private window; log out in the first → the first window's
   session is rejected, the private window stays signed in.
6. A: edit a note, then navigate away without saving → asked to confirm.

See `docs/api-contract.md` for status codes and `data-model.md` for expiry rules.
