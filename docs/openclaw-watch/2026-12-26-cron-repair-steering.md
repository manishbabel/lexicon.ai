# OpenClaw watch: 2026-12-26

Note: the baseline digest (`2026-05-29-baseline.md`) is not in the repo, so this digest uses its intended structure.

## What shipped
Sources: github.com/openclaw/openclaw/releases, plus the 2026.12.21 changelog on raw.githubusercontent.com. docs.openclaw.ai and releasebot.io were unreachable from this session (not on the network allowlist), so beta details come from the GitHub releases page only.

| Version | Date | Type | Headline |
|---|---|---|---|
| 2026.12.24-beta.1 | 25 Dec | beta | Rollback keeps chats and restores HEARTBEAT.md. Partial sends are followed by the full answer. Sessions resume after their idle workspace is removed. Plugin and skill installs show a review card first. |
| 2026.12.21 | 25 Dec | stable | See below (3,361 commits, 157 contributors). |
| 2026.12.21-beta.3 | 24 Dec | beta | Shell approvals are bound to the program and script. Read-only requests stay read-only across restarts. Interrupted turns resume after a restart. |
| 2026.12.20 | 24 Dec | stable | Only stats were visible. |
| 2026.12.21-beta.2 | 23 Dec | beta | Incoming messages are persisted on restart and processed ahead of background results. A stale copy can't overwrite a valid config edit. |

Stable 2026.12.21 highlights:
- **Cron/heartbeat:** a failed automation check triggers the originating chat's agent to investigate and attempt a fix, and a later scheduled run verifies the repair.
- **Runtime:** steering moves corrections ahead of queued messages while chat order is preserved. Context-handoff labels appear when a new model starts with partial history. Audio input is supported.
- **Gateway:** admin system notifications for channel and plugin failures, a stopped config watcher, low disk, sustained overload and Node.js security patches. Optional OpenTelemetry tracing.
- **Security:** per-command approval for SSH in Ask and Auto modes.

## What's notable
1. **Self-repairing cron.** A failed job hands control back to the agent that created it, then the next run confirms the fix.
2. **Restart durability.** Incoming messages are persisted before processing, interrupted turns resume, and user input takes priority over background results.
3. **Steering priority.** Corrections jump the queue, but ordinary messages stay in order.
4. **Approvals bound to the exact program and script, not a command string.**
5. **Operator health notifications.** Failures of the config watcher, channels, disk and overload surface as system alerts.

## What we can use in Lexicon (ranked by value/effort)
1. **Cron failure -> agent repair loop (high value, medium effort).** `src/cron/scheduler.py` (`_execute_job` at line 177, `_execute_agent` at line 266). On failure, enqueue a follow-up run for the originating session with the error, then verify on the next run.
2. **Steer ahead of the queue, keep chat order (medium value, low effort).** `src/engine/queue.py` already has steer callbacks (`register_steer_callback`, line 208) and `QueueMode`. Audit that steer messages are prioritised and the rest stay FIFO.
3. **Persist-on-receive and resume interrupted turns (medium value, medium effort).** `src/engine/queue.py` (`enqueue`, `_drain_session`) and `src/gateway/session.py`.
4. **Pre-run hook for tool approval bound to the script (medium value, low effort).** `src/engine/hooks/builtin.py` and `src/engine/hooks/registry.py`.
5. **Context-handoff label on model switch (low value, low effort).** `src/engine/llm/router.py`.
6. **Admin health notifications (low value, medium effort).** `src/gateway/server.py`.

`src/engine/heartbeat.py` does not exist in this repo, so no heartbeat item is listed.

## My picks to spike next
- **#1** (cron failure repair loop). It has the clearest payoff and the smallest surface in `src/cron/scheduler.py`.
- **#2** as a quick audit of `src/engine/queue.py`.
