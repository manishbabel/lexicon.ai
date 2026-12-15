# OpenClaw Watch — 2026-12-15

**Covers:** 2026.5.27 (prev stable) → 2026.12.11 (current stable)  
**Beta:** 2026.5.28-beta.2 → 2026.12.12-beta.3  
**Last checked:** 2026-12-15

---

## What Shipped

| Version | Date | Headline |
|---------|------|----------|
| **2026.8.1** | 2026-08-30 | Major release — Swarm parallel subagents, background memory consolidation ("Dreaming"), provider-side compaction, conversation-bound automations, Supervisor mode |
| **2026.12.1** | 2026-12 | Largest release (3,184 PRs, 180 contributors) — Code Mode batching, selective tool loading, Templates manifest, steering-during-run, full result budget |
| **2026.12.9** | 2026-12-11 | Gateway memory reductions, faster session lists, subagent batch answers |
| **2026.12.10** | 2026-12-12 | Chat controls, compaction/replay fixes, goal and subagent handling |
| **2026.12.11** | 2026-12-14 | Current stable (226 commits, 164 PRs) |
| **2026.12.12-beta.3** | 2026-12-14 | Current beta — compaction deadline restore, non-blocking memory lookups, automation failure resilience |

---

## What's Notable (patterns worth porting)

### 1. Swarm parallel subagents (2026.8.1)
`openclaw` added an experimental **Swarm** that fans out bounded parallel subagents and collects their yielded results back into the requester. The scheduler caps active subagents (`--max-starts`) and each child can resume the parent conversation when it yields. This is a first-class fan-out / gather primitive in the runtime — not bolted onto the orchestrator after the fact.

### 2. Background memory consolidation — "Dreaming" (2026.8.1)
A background process promotes provenance-qualified conversation material into long-term memory, running between sessions (off the hot path). It keeps a Dream Diary for review and can be disabled. Crucially, it tracks *source sessions* so `memory forget` removes derived entries while keeping transcripts intact. This decouples consolidation latency from retrieval latency.

### 3. Selective tool loading (2026.12.1)
The agent now loads skill/plugin instructions **only for tools a task actually needs**, rather than hydrating the full tool catalog on every message. The search was batched in 2026.8.1 (`batched tool_search`) and the selective-load policy landed in 2026.12.1. Combined, this significantly shrinks context overhead for agents with many registered tools.

### 4. Templates as portable agent manifests (2026.12.1)
Templates bundle agent instructions, skills, plugins, and automations into a single distributable folder (a `CLAW.md` manifest in 2026.11.33). Offline install (`openclaw templates add ./my-template`) works without a live provider. This is a packaging layer above skills — a shareable, reproducible agent configuration unit.

### 5. Automation failure resilience + non-blocking memory (2026.12.12-beta.3)
Two low-effort wins from the current beta: recurring automations now **stay scheduled** after ordinary command failures (previously one failed job could halt the schedule), and memory/retrieval lookups run off the main chat path so they no longer block responses. The compaction path also restores deadlines correctly when a compacted conversation is reopened.

---

## What We Can Use in Lexicon

Ranked by value/effort ratio (highest first). All file paths verified to exist in this repo.

### ★★★ Selective tool loading — `src/engine/tools/registry.py`
**Value: High / Effort: Low**  
`src/engine/tools/registry.py` already enumerates registered tools. Adding a per-task filter (which tools are relevant given current context) mirrors exactly what OpenClaw 2026.12.1 ships. This shrinks prompt size on every turn for agents with many tools — Lexicon's meeting copilot context is already token-sensitive. Spike: add a `filter_for_task(task_description)` method to the registry.

### ★★★ Non-blocking memory search — `src/engine/memory/search.py`
**Value: High / Effort: Low**  
`src/engine/memory/search.py` runs synchronously in the retrieval path today. Making memory lookups async (off the hot path, result merged before the LLM call if ready, skipped if not) matches the beta pattern and directly reduces perceived latency for Lexicon users during live meetings. Spike: wrap `search.py` calls in a timeout-guarded async fetch.

### ★★ Background memory consolidation — `src/engine/memory/manager.py`, `src/engine/memory/episodic.py`
**Value: High / Effort: Medium**  
`src/engine/memory/manager.py` and `src/engine/memory/episodic.py` handle write and retrieval but consolidation happens inline. A background worker that periodically promotes high-signal episodic entries into longer-term storage (without blocking the session) would mirror OpenClaw's Dreaming. Spike: add a `consolidate()` background job callable from `src/cron/scheduler.py`.

### ★★ Automation failure resilience — `src/cron/scheduler.py`, `src/cron/store.py`
**Value: Medium / Effort: Low**  
`src/cron/scheduler.py` should be audited for whether a failed job removes or disables the schedule entry. If it does, adding a `max_consecutive_failures` threshold (keep scheduled until N failures, then pause+alert) matches what OpenClaw ships in 2026.12.12-beta.3 and prevents silent schedule death.

### ★ Swarm parallel subagents — `src/engine/orchestrator.py`
**Value: High / Effort: High**  
`src/engine/orchestrator.py` is the natural home for fan-out. OpenClaw's Swarm pattern (bounded parallel runs, yielded results collected by parent) is architecturally sound but requires careful state isolation. Worth watching through the beta cycle before spiking — the 2026.8.1 Swarm is still marked experimental.

---

## My Picks for What to Spike Next

1. **Selective tool loading** (`src/engine/tools/registry.py`) — straightforward filter on an already-enumerated registry; immediate context savings.
2. **Non-blocking memory search** (`src/engine/memory/search.py`) — async wrapper is low-risk and directly improves live-meeting responsiveness.
3. **Automation resilience** (`src/cron/scheduler.py`) — a one-line threshold check that prevents silent schedule failures.
