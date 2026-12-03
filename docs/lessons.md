# Lessons

When an agent gets something wrong in a way that keeps happening, or a step causes friction,
add a line. Generic lessons are copied to orca-kit's `docs/lessons.md` for the next kit version.

| Date | What happened | Fix | Generic? |
|---|---|---|---|
| 2026-12-03 | Orca starts Claude workers with `--permission-mode default`, overriding the repo's `defaultMode: auto`; every read and edit prompted the owner | Owner switches each worker to auto at its first prompt; look for an Orca setting | yes |
| 2026-12-03 | New worktrees show Claude's "trust this folder" screen; unanswered for 10 min, starts failed and one task hit Orca's 3-strike breaker | Start workers only when the owner is at the Orca window; batch starts | yes |
| 2026-12-03 | Parallel starts once lost the first keystroke (`laude: command not found`) | Transient; retry in a fresh workspace, not the same one | yes |
| 2026-12-03 | Planner's brief gave the wrong test DB login (`postgres/postgres` vs `jot/jot`) | Briefs point at `.env.example` instead of repeating values | yes |
| 2026-12-03 | No task linked list items to their notes; found in review of T014 | When writing tasks, walk each user story click by click across tasks | yes |
| 2026-12-03 | Workers ran `git pull`/`cd` in the planning repo | Briefs say the planning repo is read-only: Read tool only, clone a private copy to check out a ref | yes |
| 2026-12-03 | A separate CI workflow would not block merges (only `check` is required) | All CI steps go inside `check`; say so in every brief | yes |
| 2026-12-03 | The contract drift test with a `PENDING` set caught a missing `409` on its first use | Keep contract tests in CI from the first route; shrink the set per PR | yes |
| 2026-12-03 | Opus on auth, sessions and note ownership; Sonnet on config, docs, UI pages and CI. No Sonnet PR needed rework | Keep the split: security boundaries on Opus | no |
