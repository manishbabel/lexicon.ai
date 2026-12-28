# OpenClaw watch — 2026-12-28

Note: the baseline digest (2026-05-29-baseline.md) is not in the repo, so this digest uses the same section layout from the task spec. Only the GitHub releases page could be read; releasebot.io is outside the session's allowed network domains. Only the first 100k of 190k characters of the releases page were read, so older entries are not covered.

## What shipped
- **2026.12.22 (stable, 2026-12-28):** summaries of long chats keep the first message, and forked chats keep the rewritten history. Subagents resume after a Gateway restart and deliver results without blocking other chats. Recurring automations no longer skip runs that came due while the Gateway was starting. `openclaw update` keeps the running Gateway if a Node upgrade blocks the restart. One rejected chat no longer interrupts others.
- **2026.12.24-beta.1 (beta, 2026-12-25):** failed upgrades can be rolled back, preserving chats and restoring `HEARTBEAT.md`. Partial sends are completed, with files revised after sending included. Messages and automations can resume a conversation whose idle workspace was removed. Knowledge pages get version compare and restore. Plugin or skill requests show an install card for review instead of installing automatically. Compaction no longer forces a reload of the whole conversation.

## What's notable
1. **Compaction preserves anchors:** the first message survives summarization, and compaction does not trigger a full reload.
2. **Durable subagents:** subagent work survives a Gateway restart and results are delivered asynchronously.
3. **Cron catch-up:** jobs that fall due during startup run instead of being skipped.
4. **Human-in-the-loop skill install:** install requests render a review card rather than auto-installing.
5. **Versioned knowledge pages and upgrade rollback:** compare/restore history, and rollback that restores state files.

## What we can use in Lexicon (value / effort)
| # | Idea | Value | Effort | File |
|---|------|-------|--------|------|
| 1 | Cron catch-up: on scheduler start, run jobs whose due time passed while down | High | Low | `src/cron/scheduler.py`, `src/cron/store.py` |
| 2 | Keep first message and system anchors when compacting | High | Low | `src/engine/context/compactor.py` |
| 3 | Persist subagent/route tasks so they resume after a gateway restart | High | Medium | `src/engine/orchestrator.py`, `src/engine/queue.py`, `src/engine/tools/route_to_agent.py` |
| 4 | Isolate per-session failures so one rejected chat does not interrupt others | Medium | Low | `src/gateway/router.py`, `src/gateway/session.py` |
| 5 | Review-before-install flow for skills | Medium | Medium | `src/engine/skills.py` |
| 6 | Version history with restore for vault notes | Medium | Medium | `src/vault/` (+ `src/engine/tools/vault_write.py`) |

## My picks to spike next
1. Cron catch-up (#1): small change, and it fixes a real reliability gap.
2. Compactor anchor preservation (#2): a few lines, plus a test.
3. Then durable subagent tasks (#3) as a design spike.

(Not a Lexicon analog: there is no `src/engine/heartbeat.py` in the repo, so the `HEARTBEAT.md` rollback item has no target.)
