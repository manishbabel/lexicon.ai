# OpenClaw Watch — 2026-12-07

**Previous check:** 2026-09-23 (stable 2026.5.27 / beta 2026.5.28-beta.2)
**Sources:** github.com/openclaw/openclaw/releases

---

## What Shipped

| Version | Date | Type | Headline |
|---------|------|------|----------|
| 2026.12.4 | Dec 7 | Stable | Security hardening, scheduling fixes, cross-device task dispatch |
| 2026.12.3 | Dec 5 | Stable | 284 commits / 259 PRs (notes not yet indexed) |
| 2026.12.6-beta.1 | Dec 5 | Beta | Memory Wiki search, skill template browser, automation placement |
| 2026.10.35 | Dec 6 | Extended-stable | Gateway-only patch: security + runtime reliability |
| 2026.11.12–13 | Nov | Stable | (Listed; no detail available from public index) |

Roughly 6+ stable builds shipped in the Oct–Dec 2026 window; notable architectural content is concentrated in 2026.12.4 and 2026.12.6-beta.1.

---

## What's Notable

### 1. Scheduled-job access isolation (security + scheduling)
OpenClaw 2026.12.4 and 2026.12.6-beta.1 close a class of privilege-escalation bugs in automation: scheduled jobs no longer inherit the session owner's tool access, automations created from read-only conversations stay read-only, and stopping a user's access also stops their already-running work. The pattern: every scheduled execution carries its own capability envelope derived at dispatch time, not at creation time.

### 2. Sandbox boundary hardening for tool calls (security)
2026.12.4 specifies that Bash runs only the command that was approved (no argument drift), and tightens sandbox limits for process access and reply attachments. 2026.12.6-beta.1 further restricts allow-once approvals to cover a single call even when identical calls are batched, and prevents partially-installed plugins from loading without capability approval.

### 3. Scheduling reliability: rate-limit recovery + watcher idempotency (scheduling)
2026.12.4 fixes two scheduling bugs: (a) editing a one-time watcher's interval no longer causes a double-fire, and (b) recurring jobs return to their normal cadence after a rate-limit back-off. 2026.10.35 (extended-stable) further hardens watchers so they stay armed when a required delivery fails.

### 4. Cross-device / cloud worker task dispatch (architecture)
2026.12.4 introduces agent-initiated task dispatch to paired devices and cloud workers. This is the first explicit "task placement" surface in OpenClaw — agents can choose where a repository-backed task runs rather than always running in-process.

### 5. Memory Wiki full-text search with morphological normalization (memory)
2026.12.6-beta.1 adds searchable, browsable Knowledge records in Memory Wiki, with stemming/lemmatization so searches match different word forms. 2026.10.35 (extended-stable) fixes a companion bug: heading-only files no longer produce oversized memory chunks.

---

## What We Can Use in Lexicon

Ranked by value-to-effort. All file paths verified to exist under `src/`.

### 1. Capability-scoped scheduled jobs — `src/cron/scheduler.py` · `src/cron/store.py`
**Value: High / Effort: Medium**
Lexicon's cron scheduler (`src/cron/scheduler.py`) does not currently snapshot the requesting agent's capability set at schedule-creation time. Following the OpenClaw pattern, jobs should carry a frozen capability envelope (allowed tools, llm provider, memory scope) stored in `src/cron/store.py` and re-validated at dispatch. This closes the same class of privilege-drift bugs OpenClaw fixed.

### 2. Single-call sandbox enforcement for tool approvals — `src/engine/runtime.py` · `src/engine/hooks/registry.py`
**Value: High / Effort: Low**
Lexicon's `src/engine/runtime.py` manages tool execution and hooks. Apply the OpenClaw "allow-once = one call" rule in `src/engine/hooks/registry.py`: a one-shot approval should be consumed on the first matching call, not shared across a batch of identical calls dispatched in the same turn. This is a small change with a high security delta.

### 3. Watcher idempotency guard on interval edits — `src/cron/scheduler.py`
**Value: Medium / Effort: Low**
When a one-time job's interval is edited before it fires, `src/cron/scheduler.py` should cancel the existing timer before rescheduling (not add a second). The OpenClaw fix is a guard on the edit path; the same logic applies to Lexicon's one-time scheduled tasks.

### 4. Memory chunk size cap for heading-only files — `src/engine/memory/transcript_index.py` · `src/engine/memory/search.py`
**Value: Medium / Effort: Low**
The OpenClaw extended-stable fix (2026.10.35) caps chunk size for documents that are all headings and no body text. `src/engine/memory/transcript_index.py` is the likely injection point; `src/engine/memory/search.py` benefits from smaller, more uniform chunks.

### 5. Cross-worker task placement signal — `src/engine/orchestrator.py` · `src/engine/queue.py`
**Value: Medium / Effort: High**
OpenClaw's new placement API lets an agent route a task to a cloud worker. Lexicon has `src/engine/orchestrator.py` and `src/engine/queue.py` as the matching surface. This is the most speculative port — worth a spike only once Lexicon has multi-process or multi-node deployments in view.

---

## My Picks for Next Spikes

1. **Spike #1 (ship it):** Allow-once enforcement in `src/engine/hooks/registry.py` — one-line guard, high security value, zero architectural risk.
2. **Spike #2 (this sprint):** Capability-frozen cron jobs (`src/cron/store.py` + `src/cron/scheduler.py`) — directly closes a privilege-drift gap; medium effort but straightforward schema addition.
3. **Spike #3 (next sprint):** Watcher double-fire guard in `src/cron/scheduler.py` — small fix, makes scheduled tasks more predictable under rapid edits.
