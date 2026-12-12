# OpenClaw Watch — 2026-12-12 Digest

> Covering releases since last check (2026-09-23). Last-seen baseline: stable 2026.5.27 / beta 2026.5.28-beta.2.

---

## What Shipped

| Channel | Version | Date | Headline |
|---------|---------|------|---------|
| Stable | **2026.12.10** | 2026-12-12 | OpenAI GPT-6.3 Astra support; persistent reasoning level; structured output + audio transcription updates |
| Stable | 2026.12.9 | 2026-12-11 | Channel routing improvements (Slack threads, Discord voice) |
| Stable | 2026.12.8 | 2026-12-10 | Maintenance; contributor-visible metadata |
| Beta | **2026.12.12-beta.1** | 2026-12-12 | Bounded provider retries; subagent run persistence across Gateway restarts; MCP session recovery; idle-chat compaction on by default; Prometheus memory gauges; Notion in Knowledge; group-chat selective replies; TLS hardening |
| Beta | 2026.12.9-beta.3 | 2026-12-10 | Memory retention for long streams; provider-aware compaction sizing; automation alert retries; Slack/Discord routing; credential masking in diagnostics |

(Prior releases 2026.9.x through 2026.12.7 filled the gap from September; visible notes were primarily dependency and model-compatibility updates — no new patterns above the bar.)

---

## What's Notable

### 1. Provider-aware compaction sizing
Compaction budgets now use token measurements from the **same provider and model** that will serve the run, rather than a fixed estimate. This prevents over-compaction (wasted context) and under-compaction (truncation errors) when providers disagree on token counts for the same text.

### 2. Bounded retry schedules in the LLM provider layer
Provider plugins can now declare a bounded retry schedule (max attempts + backoff cap) that the runtime honours without spinning up a second retry loop. The result is a single, predictable retry path that surfaces errors faster and avoids runaway back-off under sustained provider outages.

### 3. Subagent run persistence through Gateway restarts
In-flight subagent runs now checkpoint their state and re-attach after a Gateway restart instead of being dropped. For short restarts (config reload, cert rotation) this is transparent to the user.

### 4. MCP HTTP session recovery
When an MCP server rejects a session ID (e.g. after a server-side restart), the Gateway now re-establishes the session automatically rather than propagating an unrecoverable error. The retry is bounded and observable.

### 5. Credential masking in diagnostics
Single-quoted credential strings are now scrubbed from diagnostic output and logs at the Gateway layer. Prevents accidental token leakage in support traces.

---

## What We Can Use in Lexicon

Ranked by value/effort (H = High, M = Medium, L = Low):

| # | Pattern | Value | Effort | Lexicon touch-points |
|---|---------|-------|--------|---------------------|
| 1 | **Provider-aware compaction sizing** | H | M | `src/engine/context/compactor.py`, `src/engine/context/token_counter.py`, `src/engine/llm/provider.py` |
| 2 | **Bounded retry schedule in LLM provider** | H | L | `src/engine/llm/router.py`, `src/engine/llm/provider.py` |
| 3 | **Credential masking in diagnostics** | M | L | `src/shared/logger.py` |
| 4 | **MCP HTTP session recovery** | M | M | `src/gateway/session.py` |
| 5 | **Subagent run persistence** | H | H | `src/engine/runtime.py`, `src/engine/queue.py` |

### Detail

**1. Provider-aware compaction sizing (H/M)**
`src/engine/context/compactor.py` currently calls `TokenCounter` with a fixed model name. `src/engine/context/token_counter.py` already imports `LLMProvider` for counting. The spike: thread the active provider/model through the compaction call so the budget is computed by the same tokeniser that will process the final prompt. Low risk — compactor is already provider-abstracted; this is a parameter pass-through.

**2. Bounded retry schedule in LLM provider (H/L)**
`src/engine/llm/router.py` resolves persona→provider but does not define retry semantics. `src/engine/llm/provider.py` holds the base class. The spike: add an optional `RetryPolicy(max_attempts, base_delay_s, max_delay_s)` dataclass to `provider.py` and honour it in `router.py`. Callers that need custom backoff declare it once instead of wrapping calls in ad-hoc retry loops. Low blast radius.

**3. Credential masking in diagnostics (M/L)**
`src/shared/logger.py` is the central logging setup. The spike: add a `ScrubFilter` log filter that redacts common secret patterns (Bearer tokens, quoted credentials) from log records. Wire it into the root logger in one place.

**4. MCP HTTP session recovery (M/M)**
`src/gateway/session.py` manages session lifecycle. The spike: on `4xx` session-rejection errors from MCP tools, attempt a bounded re-establish before surfacing the error.

**5. Subagent run persistence (H/H)**
`src/engine/runtime.py` and `src/engine/queue.py` manage run lifecycle. This is a larger architectural change — requires a checkpoint store and re-attach logic. Good candidate for a future planning spike but not a quick win.

---

## My Picks for Next Spikes

1. **Start here → Bounded retry in `src/engine/llm/provider.py`** — highest value-to-effort ratio, self-contained, reduces fragile ad-hoc retry wrapping already visible in the codebase.
2. **Then → Credential masking in `src/shared/logger.py`** — one-file change with real security value.
3. **Plan → Provider-aware compaction sizing** — requires a small interface change across three files but the payoff (accurate context budgets) is meaningful for long-running agents.
