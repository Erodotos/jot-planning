# Feature Specification: Walking Skeleton (Accounts + Notes)

**Feature Branch**: `001-walking-skeleton`

**Created**: 2026-11-29

**Status**: Done (2026-12-03)

**Input**: User description: "Slice 1 walking skeleton (features F1 Accounts and sessions + F2
Notes), as defined in docs/roadmap.md: sign up, log in, write a Markdown note with live preview
and sanitised HTML, list newest edit first (no paging), view and edit, log out (session revoked
server-side). Every note route requires a session; users only see their own notes. Notes carry a
version number incremented on every save (no conflict check yet). One `docker compose up`,
migrations on start, API integration tests for auth and own-notes-only."

## Clarifications

### Session 2026-11-29

- Q: Should note edits save on an explicit Save or automatically as the user types? → A: Explicit Save button (plus Ctrl/Cmd+S); warn before leaving with unsaved changes.
- Q: On sign-up with an already-registered email, say so or stay neutral? → A: Say "an account with this email already exists"; revisit account enumeration in slice 9.
- Q: How long should a session stay signed in? → A: 7 days without use, 30 days at most regardless of use.
- Q: Which Markdown features should notes support? → A: CommonMark plus GitHub extras (tables, task lists display-only, strikethrough, autolinks); raw HTML stripped.
- Q: Can a user have several sessions at once, and what does Log out end? → A: Many sessions allowed; Log out ends only the current one ("log out everywhere" is slice 9).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Sign up, log in and log out (Priority: P1)

A new person creates an account with their email and a password, is signed in, and can later
log out and log back in. Logging out ends the session everywhere it was used: a copied session
no longer works.

**Why this priority**: Nothing else in Jot works without an identity; every note belongs to a
user and every note action requires a session.

**Independent Test**: Sign up, confirm you are signed in, log out, confirm protected pages and
requests are refused, log in again with the same credentials.

**Acceptance Scenarios**:

1. **Given** no account for `ana@example.com`, **When** she signs up with that email and a valid
   password, **Then** her account is created and she is signed in.
2. **Given** an account exists, **When** someone signs up again with the same email (in any
   letter case), **Then** sign-up is refused with "an account with this email already exists"
   and no second account exists.
3. **Given** an account exists, **When** the user logs in with the correct email and password,
   **Then** they are signed in and land on their note list.
4. **Given** an account exists, **When** someone logs in with a wrong password or an unknown
   email, **Then** they see the same generic "email or password is incorrect" message in both
   cases.
5. **Given** a signed-in user, **When** they log out, **Then** their session is ended on the
   server and any later request using that session is treated as not signed in; their sessions
   in other browsers stay signed in.
6. **Given** no session, **When** anyone requests any note page or note operation, **Then** it
   is refused as unauthenticated and the web app sends them to the login page.

---

### User Story 2 - Write and list my notes (Priority: P1)

A signed-in user creates a note with a title and a Markdown body, sees a live preview of the
rendered Markdown while typing, saves it, and sees it in their note list, most recently edited
first.

**Why this priority**: Writing notes is the product; together with Story 1 this is the thinnest
end-to-end path.

**Independent Test**: Sign in, create two notes, confirm both appear in the list with the most
recently edited first, and the preview matches the Markdown.

**Acceptance Scenarios**:

1. **Given** a signed-in user, **When** they create a note with a title and Markdown body and
   save it, **Then** it is stored with them as owner and version 1, and appears at the top of
   their list.
2. **Given** a user is typing in the body, **When** the text changes, **Then** the preview shows
   the rendered Markdown without the user having to save.
3. **Given** a body containing script tags, event-handler attributes or `javascript:` links,
   **When** it is previewed or viewed, **Then** no script runs and the dangerous parts are
   removed from the rendered output.
4. **Given** a user with several notes, **When** they open the note list, **Then** they see all
   of their notes (title and last-edited time), ordered by last edit, newest first.
5. **Given** a user with no notes, **When** they open the list, **Then** they see an empty state
   inviting them to create one.

---

### User Story 3 - View and edit a note (Priority: P1)

A signed-in user opens one of their notes, reads the rendered Markdown, edits the title or body,
and saves. Each save increases the note's version number.

**Why this priority**: Editing completes the create–read–update loop and introduces the version
number later slices build on (conflicts, history).

**Independent Test**: Open an existing note, change the body, save, reload, and confirm the
change persisted, the version went up by one, and the note moved to the top of the list.

**Acceptance Scenarios**:

1. **Given** a note at version *n*, **When** its owner saves a change, **Then** the change is
   stored, the version becomes *n + 1*, and its last-edited time updates.
2. **Given** a note, **When** its owner opens it, **Then** they see the title, rendered body,
   version and last-edited time.
3. **Given** a note owned by user A, **When** user B tries to view, list or edit it by any
   means, **Then** B gets a "not found" response, identical to a note that does not exist.

---

### User Story 4 - Run the whole app with one command (Priority: P2)

A developer clones the repos and starts the full app (database, API, web app) with one
command. The database schema is created or upgraded automatically on start.

**Why this priority**: Required by `product.md` "done means" and makes every later slice
demonstrable; it is developer-facing rather than user-facing.

**Independent Test**: On a clean machine with only the container tool installed, run the start
command, open the app in a browser, and complete Stories 1–3.

**Acceptance Scenarios**:

1. **Given** a clean checkout and an empty database, **When** the developer runs the start
   command, **Then** the schema is created and the app is usable without any manual step.
2. **Given** a database from an earlier version, **When** the app starts, **Then** pending
   schema changes are applied automatically and existing data is kept.

---

### Edge Cases

- Sign-up with an invalid email format, or a password shorter than 8 or longer than 256
  characters, is refused with a field-level message.
- Emails are compared case-insensitively and with surrounding spaces trimmed.
- A note saved with an empty title is shown as "Untitled"; an entirely empty note (no title, no
  body) cannot be saved.
- A title longer than 200 characters or a body larger than 100,000 characters is refused with a
  clear message.
- Requesting a note id that does not exist, or one in a malformed format, returns "not found".
- A session that has expired (7 days idle or 30 days old) is treated exactly like a logged-out
  session.
- Navigating away, closing the tab or logging out with unsaved edits asks for confirmation
  first.
- Saving with no actual change still counts as a save (version increments) — keeps the rule
  "every save is a version" simple for slice 5.

## Requirements *(mandatory)*

### Functional Requirements

**Accounts and sessions**

- **FR-001**: Users MUST be able to sign up with an email address and a password.
- **FR-002**: Email addresses MUST be unique per account, compared case-insensitively.
  Signing up with a taken email MUST be refused with "an account with this email already
  exists" (enumeration hardening is revisited with rate limiting in slice 9).
- **FR-003**: Passwords MUST be at least 8 characters and MUST be stored only as a slow,
  salted one-way hash; the plain password is never stored or logged.
- **FR-004**: A successful sign-up MUST sign the user in.
- **FR-005**: Users MUST be able to log in with email and password; failed logins MUST show the
  same message whether the email is unknown or the password is wrong.
- **FR-006**: A session MUST be carried in a cookie that page scripts cannot read and that is
  sent only over secure connections outside local development.
- **FR-007**: Sessions MUST expire after 7 days without use, and 30 days after sign-in
  regardless of use.
- **FR-008**: A user MAY have several active sessions (e.g. two browsers). Logging out MUST
  end the current session on the server, so its cookie is rejected afterwards, and MUST leave
  the user's other sessions active.
- **FR-009**: Every operation except sign-up and login MUST require a valid session and refuse
  unauthenticated requests.
- **FR-010**: The app MUST let a signed-in user see who they are signed in as (their email).

**Notes**

- **FR-011**: Signed-in users MUST be able to create a note with a title and a Markdown body.
- **FR-012**: Each note MUST record its owner, created time, last-edited time and a version
  number that starts at 1 and increases by exactly 1 on every save.
- **FR-013**: Users MUST be able to list their own notes, ordered by last-edited time, newest
  first, with no paging in this slice.
- **FR-014**: Users MUST be able to open one of their notes and see its title, rendered body,
  version and last-edited time.
- **FR-015**: Users MUST be able to edit the title and body of their own notes and save.
- **FR-015a**: Saving MUST be explicit (a Save button and Ctrl/Cmd+S); there is no autosave.
  Leaving the editor with unsaved changes MUST ask the user to confirm before discarding them.
- **FR-016a**: Notes MUST render CommonMark plus GitHub-style tables, task lists (display
  only, not clickable), strikethrough and autolinked URLs. Raw HTML in a note MUST NOT be
  rendered as HTML.
- **FR-016**: The editor MUST show a live preview of the rendered Markdown as the user types.
- **FR-017**: Rendered Markdown MUST be sanitised everywhere it is displayed so that no script,
  event handler or `javascript:` URL from note content can run.
- **FR-018**: A user MUST NOT be able to see, list or change another user's notes; any attempt
  MUST return "not found", indistinguishable from a note that does not exist.
- **FR-019**: Each save MUST accept but not yet check the version the edit was based on; stale
  saves are accepted in this slice (conflict rejection arrives in slice 3).

**Running and testing**

- **FR-020**: The whole app MUST start with one command and apply schema changes automatically
  on start.
- **FR-021**: Automated API integration tests MUST cover every acceptance scenario in Stories
  1 and 3 that concerns authentication, logout revocation and own-notes-only access.

### Key Entities

- **User**: a person with an account. Email (unique, case-insensitive), password hash, created
  time.
- **Session**: a signed-in period for one user. Belongs to a user; created time, last-used
  time, expiry; can be revoked.
- **Note**: a Markdown document owned by one user. Title, body, owner, version, created time,
  last-edited time.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A new user can go from the sign-up page to a saved first note in under 1 minute.
- **SC-002**: The live preview reflects typed changes within half a second for notes up to
  10,000 characters.
- **SC-003**: 100% of the authentication, logout-revocation and own-notes-only scenarios have a
  passing automated test, and CI runs them on every PR.
- **SC-004**: A session used after logout is rejected in 100% of tested cases.
- **SC-005**: From a clean checkout, a developer has the app running in a browser with one
  command and no manual setup steps.
- **SC-006**: None of a standard set of script-injection payloads in a note body executes in
  preview or view.

## Assumptions

- Out of scope for this slice: sharing, public links, conflict rejection, live updates,
  presence, history, notebooks, tags, pinned/archived, search, deleting notes and trash,
  password reset, rate limiting, "log out everywhere", sign-up enumeration hardening (slices
  2–9 in `docs/roadmap.md`).
- Notes cannot be deleted in this slice; delete arrives with trash in slice 8.
- No email verification on sign-up; product does not require it.
- A single web app talks only to the API; the API is the only thing that touches the database
  (from `product.md`).
- Users have a modern desktop browser; mobile layouts are not a goal for this slice.
