# OpenClaw watch — 2026-12-30

Baseline: stable 2026.5.27 / beta 2026.5.28-beta.2. (No baseline digest exists in the repo.)

## What shipped
- **2026.12.23 stable** (29 Dec; 209 commits, 183 PRs, 69 contributors). Itemized notes live at docs.openclaw.ai, which is blocked from this session, so only the metadata is verified.
- **2026.12.24-beta.3** (28 Dec). Notes read from the GitHub releases page. The Fixes section was truncated.
- Several other stable builds exist in between (2026.12.20-22, 2026.11.35). Their notes were not readable.
- Not reachable: releasebot.io and docs.openclaw.ai (outside the allowed network domains).

## What's notable (from beta.3 notes)
1. **Durable outbound queue.** Messages queued during a platform outage send on recovery, even after more than 10 minutes. After a restart the queue retries temporary read failures.
2. **Access recheck at dequeue.** Permissions are rechecked before a queued message runs or joins an in-progress reply.
3. **Denied stays denied.** A model retry or fallback can't turn a denied command into a successful scheduled run. Background results, cron jobs and resumed replies follow the same tool policy as ordinary messages in that room.
4. **Summarization fallback.** When auto-summarization (compaction) hits a rate limit, it tries fallback models.
5. **Session hygiene.** Reusing a subagent session no longer mixes up task completions. Heartbeats work even when a transcript header mismatches. Cron runs no longer look stuck while a subagent works.

## What we can use in Lexicon (ranked value/effort)
| # | Idea | Value | Effort | Files |
|---|------|-------|--------|-------|
| 1 | Compaction falls back to alternate models on rate limit | High | Low | `src/engine/context/compactor.py`, `src/engine/llm/router.py` |
| 2 | Cron/agent runs inherit the same tool policy as interactive sessions, and fallback can't bypass a denial | High | Med | `src/cron/scheduler.py` (`_execute_agent`), `src/engine/tools/registry.py` |
| 3 | Recheck sender permission when `_drain_session` dequeues | Med | Low | `src/engine/queue.py` |
| 4 | Persist and retry queued messages across restarts or outages | Med | Med | `src/engine/queue.py`, `src/gateway/session.py` |
| 5 | Keep cron job status "running" while subagents work | Low | Low | `src/cron/scheduler.py`, `src/engine/orchestrator.py` |

All paths verified to exist. Whether each gap actually exists in Lexicon is unchecked; confirm when spiking.

## My picks to spike next
1. **#1**: small and self-contained, and it gives us resilience.
2. **#2**: the most important of the security-flavored items.
