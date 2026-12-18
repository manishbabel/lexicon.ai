# OpenClaw watch — 2026-12-18

Note: no baseline digest exists in this repo, so this follows the intended structure. Source: GitHub releases page only (docs.openclaw.ai was unreachable from the session; only the first ~100k of 188k chars of the page were read). Treat details as headline-level.

## What shipped
- **2026.12.15 (stable, 2026-12-18):** ACP agents accept mid-task corrections (steering); chats recover results from subagents that finished before a Gateway restart; model switch/fallback shows a divider noting what context (summary/recent turns) the new model got; Control UI explains failed replies with recovery actions; local model download via Ollama/llmman.
- **2026.12.18-beta.1 (beta):** bulk memory import (all agents / LanceDB per agent); per-guest tool-call approval (once, session, or saved to a role); suggested script/instruction improvements for automations from prior runs; one-time reminders survive restarts during delivery retries and respect provider rate limits; faster long chats after compaction.
- Earlier in range (from search snippets, unverified): 2026.12.1 Tool Search; 2026.11.10 Markdown vault of linked people/projects/decisions.

## What's notable
1. Steering: corrections injected into a running agent turn instead of restart.
2. Durable subagent results across restarts.
3. Durable one-shot reminders with retry + rate-limit backoff.
4. Scoped tool approvals (once / session / role).
5. Self-improving automations: propose edits from run history.

## What we can use in Lexicon (value/effort)
| # | Idea | Value | Effort | Target |
|---|------|-------|--------|--------|
| 1 | Persist one-shot cron jobs + delivery retry state so restarts don't drop them | High | Low | `src/cron/store.py`, `src/cron/scheduler.py` |
| 2 | Persist finished subagent/route results and re-attach on gateway restart | High | Med | `src/engine/orchestrator.py`, `src/gateway/session.py` |
| 3 | Mid-turn steering (user correction while agent runs) | Med | Med | `src/engine/runner.py`, `src/engine/queue.py` |
| 4 | Model-switch divider recording context handed to fallback | Low | Low | `src/engine/llm/`, `src/engine/runtime.py` |
| 5 | Scoped tool approvals | Med | Med | `src/engine/tools/registry.py`, `src/engine/hooks/` |

## Picks to spike next
1. Durable one-shot cron jobs (#1) — small, fixes a real reliability gap.
2. Subagent result recovery (#2).
