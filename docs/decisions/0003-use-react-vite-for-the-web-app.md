# 0003: Use React 19, Vite and TypeScript for the web app

Status: Accepted (2026-11-29)

## Context
The SPA needs an editor with live Markdown preview, and later live updates, presence, diffs and
conflict resolution UI. It talks only to the API.

## Options
- A. React 19, Vite, TypeScript strict, React Router, TanStack Query. Largest ecosystem, well
  known to agents; more boilerplate.
- B. SvelteKit in SPA mode. Less code, smaller bundles; smaller ecosystem.
- C. Vue 3 with Pinia. Middle ground.

## Decision
A (owner choice). Tests with Vitest + Testing Library; ESLint + Prettier. API types are
generated from `docs/openapi.yaml` with openapi-typescript. In Compose the built SPA is served
by nginx, which also proxies `/api` to the API.

## Consequences
- Constitution rule X for `jot-web`: Prettier, ESLint and `tsc --noEmit` clean in CI.
- Browser end-to-end tests (Playwright) are not in slice 1; revisit when two-browser flows arrive.
