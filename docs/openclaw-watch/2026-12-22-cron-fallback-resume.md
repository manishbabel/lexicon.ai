# OpenClaw watch — 2026-12-22

## What shipped
- **2026.12.17** (stable, 21 Dec) — 241 commits / 199 PRs. GitHub page carries no notes (see docs.openclaw.ai/releases/2026.12.17); not analysed.
- **2026.12.18-beta.3** (pre-release, 21 Dec) and **beta.2** (19 Dec).
- **2026.11.34** (gateway-only extended-stable, 21 Dec).

Headlines come from the GitHub releases page; the stable 12.17 notes could not be read.

## What's notable
1. **Crash-safe scheduled work** — after restart, overdue one-shots don't run twice; completed writes aren't repeated; cron sessions restore skill tools and resume from the compacted transcript; malformed triggers are rejected, not run unconditionally.
2. **Fallback models resume from recorded tool results** — on quota exhaustion a compatible fallback continues without redoing finished tool calls. Pre-dispatch failures don't burn the primary's retry.
3. **Memory forget is scoped** — forgetting a session stops at paragraph/list/session-ID boundaries and leaves unrelated memories searchable.
4. **Approval/safety hardening** — saved command approvals are bound to the working directory; resets refuse to clear credentials if workspace/DB would be lost; image/media outputs never overwrite inputs.
5. **Compaction keeps tool call/result pairs together**, even with delayed results.

## What we can use in Lexicon (value/effort ranked)
| # | Idea | Value | Effort | File |
|---|------|-------|--------|------|
| 1 | Idempotent job execution: record completion per run, skip overdue one-shots already run after restart; validate triggers on add | High | Low | `src/cron/scheduler.py`, `src/cron/store.py` |
| 2 | Compactor must never split a tool call from its (delayed) result | Med | Low | `src/engine/context/compactor.py` |
| 3 | Fallback that replays recorded tool results instead of restarting the turn | High | Med | `src/engine/llm/router.py`, `src/engine/runner.py` |
| 4 | Boundary-scoped memory deletion | Med | Low | `src/engine/memory/manager.py` |
| 5 | Cron sessions restore tools + compacted transcript on resume | Med | Med | `src/engine/runtime.py` |

## Picks to spike next
1. Idempotent cron restarts (#1) — smallest change, clearest correctness win.
2. Compactor tool-pair invariant test (#2).
3. Fallback replay (#3) once #1 lands.

Note: `2026-05-29-baseline.md` referenced by the task does not exist in the repo; this digest sets the structure.
