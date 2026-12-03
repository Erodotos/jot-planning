# Roadmap

Written by the planner from `product.md`, approved by the owner.

## Features
| # | Feature | What it covers | Slice | Status | Spec |
|---|---|---|---|---|---|
| F1 | Accounts and sessions | Sign up, log in, log out (server-side revoke), HTTP-only session cookie, every route behind a session | 1 | done | [001](../specs/001-walking-skeleton/spec.md) |
| F2 | Notes | Create, list, view and edit your own notes: title, Markdown body, live preview, sanitised HTML | 1 | done | [001](../specs/001-walking-skeleton/spec.md) |
| F3 | Sharing and permissions | Share by email as viewer or editor, change or revoke, editor limits, `404` instead of `403`, revocable public link | 2 | approved | |
| F4 | Edit conflicts | Version number on every note, stale save rejected with `409` plus latest text, UI to choose | 3 | approved | |
| F5 | Live updates and presence | Open note updates when someone else saves (WebSocket or SSE), list shows who is viewing | 4 | approved | |
| F6 | History | A version per save, history panel with author and time, diff against current, owner restores | 5 | approved | |
| F7 | Organising | Notebooks (flat), per-user tags created on first use, pinned, archived, filter, sort, cursor pagination | 6 | approved | |
| F8 | Search | Full-text search over own and shared notes, ranked, highlighted snippet, combines with tag and notebook filters | 7 | approved | |
| F9 | Trash | Delete to trash, restore within 30 days, background purge job | 8 | approved | |
| F10 | Account safety | Password reset (time-limited single-use token, logged in dev), login rate limit per IP and per email, "log out everywhere", review sign-up email enumeration | 9 | approved | |

Out of scope (stretch goals): character-level co-editing (CRDTs), attachments, mobile apps,
OAuth, end-to-end encryption.

## Slices
A slice is the thinnest end-to-end path through a feature: every layer it touches, nothing more.

| Slice | Goal | Status |
|---|---|---|
| 1 | **Walking skeleton.** A user signs up, logs in, writes a note with a live preview, sees it in their list, edits it, logs out. Runs with one `docker compose up`, migrations run on start, CI runs API integration tests. | done 2026-12-03 |
| 2 | Two users share a note as viewer or editor; every permission rule has an integration test; no-access returns `404`. | approved |
| 3 | Two editors save the same note; the stale save gets `409` with the latest text and the UI lets the user choose. | approved |
| 4 | An open note updates live when another user saves it; the list shows who else is viewing. | approved |
| 5 | Every save is a version; the owner sees the history, a diff, and restores an old version. | approved |
| 6 | Notes can be put in notebooks, tagged, pinned and archived; the list filters, sorts and pages with cursors. | approved |
| 7 | Search finds own and shared notes, ranked, with snippets, and combines with filters. | approved |
| 8 | Deleted notes go to trash, can be restored, and are purged after 30 days. | approved |
| 9 | Password reset and login rate limiting. | approved |

Slice 9 completes the "done means" list in `product.md`.

### Slice 1 in detail
**In:** signup, login, logout, session check on every note route; note create, list (newest
edit first, no paging yet), view, edit; Markdown preview with sanitised HTML; Postgres in
Compose with automatic migrations; API integration tests for auth and "you only see your own
notes"; the SPA served by the same Compose setup; a `version` column on notes, incremented on
every save (no `409` check until slice 3).

**Out (later slices):** sharing, conflicts, live updates, history, notebooks, tags, search,
trash, password reset, rate limiting.

**Why this order:** sharing comes second because conflicts, live updates and shared search all
need two users on one note. Conflicts come before live updates so no slice can lose work.
History and organising are independent and come next. Search waits until sharing and filters
exist so it is built once. Reset and rate limiting are self-contained hardening, last.

## Resolved questions
1. **Version column from slice 1?** Yes: notes carry `version` from slice 1; slice 3 adds the
   `409` check without a migration. (owner, 2026-11-29)
2. **Account safety earlier?** No: password reset and rate limiting stay in slice 9.
   (owner, 2026-11-29)
