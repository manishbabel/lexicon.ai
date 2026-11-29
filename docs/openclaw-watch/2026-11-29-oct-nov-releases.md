# OpenClaw Watch — 2026-11-29

Covers releases from **2026.5.27** (previous baseline) through **2026.11.12** (new stable) and **2026.12.1-beta.1** (new beta). Roughly 6 months of shipping.

---

## What shipped

| Version | Date | Type | Headline |
|---|---|---|---|
| **2026.11.12** | 2026-11-29 | Stable (latest) | Reply-ordering correctness, cron completion semantics, router resilience, memory chunking fixes |
| 2026.11.11 | 2026-11-29 | Stable | Minor patch (no detailed notes available) |
| 2026.11.10 | 2026-11-25 | Stable | (details not available) |
| 2026.10.34 | 2026-11-26 | Extended-stable | Gateway-only patch: GPT-6.2 support, channel delivery fixes, retired model cleanup |
| **2026.12.1-beta.1** | 2026-11-28 | Beta (latest) | Prompt cache warmup, 85%-threshold auto-compaction, worker memory budgeting, subagent settling, JWT proxy auth |

Sources: [GitHub releases](https://github.com/openclaw/openclaw/releases), release tag pages.

---

## What's notable (patterns worth tracking)

### 1. Scheduled task completion semantics
OpenClaw fixed a correctness bug: tasks were marked `success` as soon as the model's tool-call was *printed*, not when it was *executed*. The fix gates the success state on actual run completion. This is a subtle async contract — enqueueing ≠ completing.

### 2. Context auto-compaction at 85% + prompt cache warmup (beta)
Two related patterns landed together in the beta. Auto-compaction triggers at 85% of context budget (not 100%), giving headroom for the LLM's reply. After compaction, the framework does a read-only cache prewarm so the new prefix is already hot for the next turn. Idle routes also get periodic prewarms to keep the cache alive.

### 3. Provider-level resilience during rate limiting
OpenClaw's router now keeps healthy models available when another provider is rate-limited: "Chat routes and provider metadata survive model picker refreshes. Healthy models stay available when another is rate-limited." This is a soft circuit-breaker: a transiently degraded provider doesn't bring down all routes that share a router instance.

### 4. Worker admission by memory budget (beta)
New workers are admitted only within a configurable memory ceiling, targeting small-machine deployments. Workers share core code pages (reducing per-worker overhead) and the scheduler counts each shared page once against the host budget. This is an explicit capacity model, not just concurrency limits.

### 5. Subagent completion settling (beta)
When a child agent finishes but its result can't be delivered (the parent turn has already moved on), OpenClaw settles the undelivered completion into the parent's history rather than dropping it. This prevents silent data loss in multi-agent workflows.

---

## What we can use in Lexicon

Ranked by value/effort. Each entry maps to a file that actually exists.

### ★★★ Cron completion semantics fix — `src/cron/scheduler.py:211`
**Value: High · Effort: Low**

`_execute_agent()` (line 266) calls `await self._enqueue_fn(...)` and returns. The calling method immediately sets `job.state.last_status = "success"` (line 212). This mirrors the OpenClaw bug exactly: success is recorded when the job is *enqueued*, not when the agent run *completes*. For long-running cron tasks (like this watch routine) the status will always show "success" even if the agent subsequently errors or never executes.

Fix: `_enqueue_fn` should accept an optional completion callback. The scheduler passes a callback that sets `last_status` only after the run finishes. The queue already plumbs callbacks (`src/engine/queue.py` has `run_handler`); the bridge is straightforward.

### ★★☆ Prompt cache warmup after compaction — `src/engine/context/compactor.py` + `src/engine/llm/claude_provider.py`
**Value: Medium · Effort: Medium**

Lexicon's `Compactor` already uses `COMPACTION_THRESHOLD = 0.85` (line 25), which aligns with OpenClaw's latest guidance — no change needed there. The new pattern is what happens *after* compaction: a cheap read-only request with the compacted history prewarms the Anthropic prompt cache prefix before the actual next turn. This cuts latency and cost on the first real request post-compaction.

Concretely: after `compact_if_needed()` returns a new message list, the caller in `src/engine/runtime.py` (wherever it invokes the compactor) could fire a background cache-prime call against `src/engine/llm/claude_provider.py` using `cache_control: {"type": "ephemeral"}` on the system prompt block.

### ★★☆ Router fallback on rate limiting — `src/engine/llm/router.py:27`
**Value: Medium · Effort: Medium**

`PersonaLLMRouter.resolve()` caches providers by name and returns the same instance every time. There is no fallback when that provider starts returning 429s. OpenClaw's pattern: maintain a "health" flag per route, suppress unhealthy routes from resolution for a backoff window, and promote the next-best route. In Lexicon this could be a thin wrapper around `_get_provider()`: catch `RateLimitError` from `src/engine/llm/provider.py`, mark the provider degraded, and retry via the `litellm` fallback path already defined in `_get_provider()`.

### ★☆☆ Worker memory budgeting — `src/engine/runner.py` + `src/engine/queue.py`
**Value: Low · Effort: High**

Lexicon doesn't gate concurrent runs by host memory today. The OpenClaw pattern (shared code pages, per-worker budget, admission control) would need a non-trivial runtime model. Hold until Lexicon shows actual OOM pressure on target machines.

### ★☆☆ Subagent completion settling — `src/engine/orchestrator.py`
**Value: Low · Effort: High**

Relevant only once Lexicon's orchestrator runs nested multi-agent trees. The current `Orchestrator` is single-depth. Watch the beta for the stable API before porting.

---

## Spike picks

**Spike 1 (this week):** Cron completion semantics — `src/cron/scheduler.py`. Low effort, high correctness impact. Affects every scheduled job including this watch routine. The fix lives entirely in `scheduler.py` and the call site in `server.py` where `set_enqueue_fn` is called.

**Spike 2 (next sprint):** Prompt cache warmup after compaction. The compactor is already well-structured; the warmup is an additive call in `src/engine/runtime.py` once `compact_if_needed` returns. Worth pairing with a measurement of cache hit rate before/after.
