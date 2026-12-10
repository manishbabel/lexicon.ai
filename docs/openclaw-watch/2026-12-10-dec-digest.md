# OpenClaw Watch — December 10, 2026

**Coverage:** 2026-09-23 → 2026-12-10  
**Previous stable:** 2026.5.27 | **Previous beta:** 2026.5.28-beta.2  
**New stable:** 2026.12.7 (Dec 9) | **New beta:** 2026.12.9-beta.2 (Dec 9)

---

## What shipped

| Version | Date | Headline |
|---------|------|---------|
| 2026.10.35 | Oct 26 | Extended-stable / LTS patch: LLM provider fixes (Gemini 2.5, Bedrock, Ollama), gateway crash reporting, subagent model retention |
| 2026.11.3 | Nov 10 | Private subagent completions; cancelled-child handoff; cron storage fault isolation |
| 2026.11.10 | Nov 25 | Knowledge memory plugin (bundled); Deep Research with cited sources; browser tab handoff |
| 2026.12.1 | Dec 1 | Templates (ready-made agents); lighter context with many plugins connected; multi-step task throughput |
| 2026.12.5 | Dec 8 | **Tool permission inheritance** across gateway/session/agent chain; **context compaction between tool calls** with summary reservation; readiness gating; last-known-good cert fallback |
| 2026.12.7 | Dec 9 | Current stable (session reliability, install verification, policy enforcement) |
| 2026.12.9-beta.2 | Dec 9 | Backup preserves Codex state; SQLite FTS5 regression fix; saved-automation permission scoping |

---

## What's notable

### 1. Tool permission inheritance — policy propagates through the call chain
Direct gateway requests, MCP apps, and sub-agents now resolve tool access from the **session or agent that makes the call**, not the entry point. Slash commands honour the channel's tool policy; channel actions respect destination rules. This eliminates privilege escalation along the orchestration chain and makes policy auditable at each hop.

### 2. Context compaction between tool calls — with guaranteed summary room
Context engines can now trigger compaction mid-turn, between tool calls rather than only at turn boundaries. The compactor **reserves space for its own summary** before evicting, so a tight window never produces a useless compaction. This directly addresses the "context runs out during a long tool-heavy turn" failure mode.

### 3. Private subagent completions — child results stay off the stream
When a parent agent spawns child tasks, their completion receipts no longer leak into the parent's streamed chat reply. Cancellation also propagates cleanly: the cancelled child's receipt doesn't block the parent from handing off to replacement work.

### 4. Knowledge memory plugin — citation-aware episodic search
OpenClaw 2026.11.10 ships a first-class Knowledge memory provider alongside Deep Research. It performs episodic search with source citations threaded into results — not just retrieved chunks but provenance metadata that travels with each fact.

### 5. Cron fault isolation — storage failures don't crash the gateway
Queued cron storage failures are now isolated: they surface as errors but do not kill the gateway process. One-shot job metadata is also cleared when a job transitions to recurring, preventing phantom single-run entries.

---

## What we can use in Lexicon

Ranked by value/effort (high value first).

### 1. Context compaction between tool calls ⭐ [Value: High / Effort: Low]
**Files:** `src/engine/context/compactor.py`, `src/engine/runner.py`

Lexicon already has `src/engine/context/compactor.py` and a token counter. The missing piece is triggering compaction *between* tool call dispatch and result injection in `runner.py`, plus reserving a fixed token budget for the summary before eviction. A one-pass change to the compactor's eviction logic and a check in the runner's tool-dispatch loop.

### 2. Tool permission scoping through the agent chain [Value: High / Effort: Medium]
**Files:** `src/gateway/session.py`, `src/gateway/router.py`, `src/engine/tools/registry.py`

Currently tool access in Lexicon is checked at the gateway entry point (`src/gateway/router.py`). The OpenClaw pattern is to carry a policy token with each session and re-evaluate it at every hop — including sub-agent invocations via `src/engine/tools/route_to_agent.py`. Requires passing session context through `src/engine/orchestrator.py` down to tool dispatch.

### 3. Private sub-agent completions [Value: Medium / Effort: Low]
**Files:** `src/engine/orchestrator.py`, `src/engine/runtime.py`

`src/engine/orchestrator.py` manages task spawning. Add a `private` flag on sub-task result publishing so completions on internal tasks are withheld from the parent's streamed output but still available for routing/handoff logic in `src/engine/runtime.py`.

### 4. Citation-aware episodic memory search [Value: Medium / Effort: Medium]
**Files:** `src/engine/memory/search.py`, `src/engine/memory/episodic.py`

`src/engine/memory/search.py` returns chunks. Extend the return type to include a `source` field (origin document / turn ID) so callers can cite retrieved facts. `src/engine/memory/episodic.py` stores the raw episodes — it already has the data; it's a schema and query surface change.

### 5. Cron storage fault isolation [Value: Medium / Effort: Low]
**Files:** `src/cron/store.py`, `src/cron/scheduler.py`

`src/cron/store.py` currently propagates write exceptions up into the scheduler. Wrap store writes in fault-isolated try/except that logs and continues rather than re-raising. Also clear one-shot metadata in `src/cron/scheduler.py` when a job becomes recurring.

---

## My picks for what to spike next

**Spike 1 — Context compaction between tool calls** (`src/engine/context/compactor.py` + `src/engine/runner.py`)  
Highest return for the least code. The infrastructure exists; it's a behavioural policy change. Prevents silent context-overflow failures in long tool-heavy sessions.

**Spike 2 — Citation-aware episodic memory** (`src/engine/memory/search.py` + `src/engine/memory/episodic.py`)  
Lexicon's value proposition is knowledge retrieval. Adding provenance to retrieved facts is a user-facing quality improvement and a foundation for the Deep Research pattern OpenClaw shipped in 2026.11.10.
