# 0004: Use Postgres 16 everywhere, with no SQLite support

Status: Accepted (2026-11-29)

## Context
`product.md` says "Postgres, or SQLite for local work" and asks for built-in full-text search
(`tsvector` or FTS5). Compose already runs a database locally.

## Options
- A. Postgres only, in Compose, CI and tests. One SQL dialect, one search implementation; local
  work needs Docker.
- B. Postgres in production, SQLite for local runs and fast tests. No Docker for quick runs; two
  dialects, two search implementations (`tsvector` vs FTS5), and tests that pass on SQLite but
  not on Postgres.

## Decision
A. Supporting both would double the work of slices 7 (search) and 3 (conflicts, row locking),
and Compose makes Postgres free locally.

## Consequences
- Search (slice 7) uses `tsvector` + GIN indexes; Postgres-specific SQL is allowed.
- Integration tests need a Postgres service container in CI.
- This uses the "or" in `product.md` in one direction; the owner can reverse it before slice 7.
