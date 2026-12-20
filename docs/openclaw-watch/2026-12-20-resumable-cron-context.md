# OpenClaw watch — 2026-12-20

## What shipped
- **2026.12.16 (stable, 2026-12-19):** 288 commits / 239 PRs / 66 contributors. Release-note body could not be read this run (docs.openclaw.ai is outside the session's allowed network domains; GitHub tag page only links to it). Stable content is therefore **unverified**.
- **2026.12.18-beta.2 (beta, 2026-12-19)** headline changes (from the GitHub releases page; list may be partial):
  - Scheduled work resumes after a Gateway restart without repeating a write that already succeeded.
  - Long conversations keep the active request in context even when large tool calls crowd out earlier messages.
  - Sensitive form values are kept out of browser snapshot labels and element refs.
  - Queued web chat messages no longer get stuck or send twice.
  - Provider updates (Gemini thinking levels, new image/reasoning-capable model recognition, Google video fix) — not relevant.

## What's notable
1. **Idempotent cron resume** — job runs track completed side effects so a restart doesn't replay them.
2. **Request-pinning in context trimming** — the user's current ask survives pruning when tool output is huge.
3. **Secret-aware tool output** — sensitive values redacted before they reach model-visible labels.
4. **Queue dedupe/stuck-message fixes** — exactly-once delivery on the chat queue.

## What we can use in Lexicon (value/effort)
| # | Idea | Value | Effort | Files |
|---|------|-------|--------|-------|
| 1 | Record per-run completed-write markers so a restarted job skips them | High | Med | `src/cron/scheduler.py`, `src/cron/store.py` |
| 2 | Always retain the latest user request when pruning/compacting around large tool results | High | Low | `src/engine/context/pruner.py`, `src/engine/context/compactor.py` |
| 3 | Dedupe/exactly-once on queued messages | Med | Low | `src/engine/queue.py` |
| 4 | Redact sensitive values in tool results before model context | Med | Low | `src/engine/tools/registry.py` |

## My picks to spike next
1. #2 (small, directly improves long meetings with big tool outputs).
2. #1 (restart-safe cron) — check `store.py` for existing run-state first.

*Caveat: verify against the full 2026.12.16 release notes once docs.openclaw.ai is allowed.*
