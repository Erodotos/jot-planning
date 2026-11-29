# 0001: Use two repos, jot-api and jot-web, joined only by the OpenAPI contract

Status: Accepted (2026-11-29)

## Context
Jot has a JSON API and a SPA that talks only to it (`product.md`). Constitution II says
components talk only through the planning repo's contract. The kit sets up one code repo per part.

## Options
- A. Two repos, `jot-api` and `jot-web`. Clear boundary, small CI per repo, agents work in
  parallel; a full local run needs both checked out, and a contract change touches two repos.
- B. One monorepo with `api/` and `web/`. One clone, one CI, easy shared types; the boundary
  is enforced only by review, and CI is slower for every change.

## Decision
A (owner choice). `jot-api` holds the Compose file and builds `jot-web` from `../jot-web`.
The contract is `docs/openapi.yaml` in this repo; both repos check against it in CI.

## Consequences
- Local setup is "clone both side by side". Publishing the web image to a registry can remove
  that later.
- A feature that changes the contract ships as: contract PR here → API PR → web PR.
