# OpenClaw watch — 2027-01-02

Baseline in state.json was 2026.5.27 / 2026.5.28-beta.2 (no baseline digest exists in the repo). Roughly seven months of releases have shipped since.

## What shipped
- **2026.12.27** (stable, latest, 2027-01-01): 101 commits / 95 PRs. The release page has no itemized notes. It lists one deprecation: `agent-list-runtime-projection` (review date 2027-01-02).
- **2026.12.26 / 2026.12.25** (stable, 2026-12-31 to 2027-01-01): no highlights on the page. They list about 40 plugin-SDK sync-to-async deprecations.
- **2026.11.36** (2026-12-31): a Gateway-only "extended-stable" line.
- **2027.1.1-beta.1** (beta, 2027-01-01): 1,065 commits since the last release. It has the only detailed notes, summarized below.

Note: docs.openclaw.ai did not resolve from this session (network policy). Details come from the GitHub release pages.

## What's notable
1. **Per-run token budgets for isolated automations.** A cron-style job can stop at the next supported step once reported usage hits its budget.
2. **Lifecycle coupling between chats and their jobs.** Deleting a chat lists its jobs first. Archiving pauses temporary jobs. One-time jobs with a lifetime stay recoverable before cleanup.
3. **Queue UX.** Queued messages can be reordered. Stop holds the queue across restarts. Channels acknowledge whether a message joined the running task or was queued. Overdue automations no longer wait behind long agent turns.
4. **Tool-gating tightening.** `sessions_create` now needs explicit `gateway.tools.allow`, separate from `sessions_spawn`. Tool arguments ignore inherited properties. Sandboxes can be recreated without restarting the Gateway.
5. **Resilience.** The Gateway waits out a provider or internet outage mid-request. `retry.provider.maxRetryWindowMs` gives HTTP 503 models longer to recover. A local history-prep failure no longer fails over to unrelated providers. Splitting a turn for summarization keeps tool calls with their results.
6. **Experimental `session.transcriptStorage: "v2"`.** Forks share history without copying it.

## What we can use in Lexicon (ranked value/effort)
| # | Idea | Value | Effort | Lexicon file |
|---|------|-------|--------|--------------|
| 1 | Per-run token budget for agent cron jobs, stopping at a step boundary | High | Low | `src/cron/scheduler.py` (`_execute_agent`), `src/cron/store.py`, `src/engine/runner.py` |
| 2 | Keep tool calls paired with their results when compaction splits a turn | High | Low | `src/engine/context/compactor.py` |
| 3 | Queue feedback: tell the channel whether a message joined the active run (steer) or queued. Overdue-cron isolation. | Med | Low | `src/engine/queue.py`, `src/gateway/router.py` |
| 4 | Retry window for 503s, and no cross-provider failover when the failure is local | Med | Low | `src/engine/llm/router.py`, `src/engine/llm/provider.py` |
| 5 | Explicit allow-list for session-creating tools | Med | Med | `src/engine/tools/registry.py`, `src/gateway/server.py` |
| 6 | Shared fork history (transcript v2) | Low | High | `src/engine/memory/transcript_index.py` |

Not applicable: there is no `src/engine/heartbeat.py` in this repo. Heartbeat-style work lives in `src/cron/`.

## My picks to spike next
1. **Token budget on cron agent runs (#1).** It is small, bounds cost on unattended jobs, and is easy to test in `src/cron/scheduler.py`.
2. **Compaction tool-pair safety (#2).** Read `compactor.py` to check whether a split can orphan a tool call, and add a regression test if it can.
3. **Steer/queue acknowledgement (#3).** Reuses existing `QueueMode` and lifecycle callbacks.

Caveat: 2026.12.2x notes were not itemized, so anything there is not covered.
