# 0005: Use server-side sessions in an HttpOnly cookie, served from one origin

Status: Accepted (2026-11-29)

## Context
`product.md` requires an HTTP-only session cookie and logout that revokes the session on the
server. The spec sets 7-day idle and 30-day absolute expiry and allows several sessions per user.

## Options
- A. Opaque random token (32 bytes) in a cookie; the server stores its SHA-256 in a `sessions`
  table and checks it on every request. Revocation is a row update; one DB read per request.
- B. Signed JWT in a cookie plus a revocation deny-list. No lookup for valid tokens, but the
  deny-list is a session table anyway, and key rotation adds work.

## Decision
A. Cookie `jot_session`: HttpOnly, SameSite=Lax, Path=/, Secure outside local dev. SPA and API
share one origin through nginx, so no CORS. CSRF defence: SameSite=Lax, JSON-only bodies, and an
`Origin` check on every POST/PUT/PATCH/DELETE.

## Consequences
- `last_used_at` is written on each authenticated request.
- "Log out everywhere" (slice 9) is one update by `user_id`.
- Serving the SPA from a different origin later would need CORS and a CSRF token review.
