# OpenClaw Watch: May–December 2026 Catch-Up Digest
*2026-12-03 · Covers 2026.5.28-beta.2 → 2026.12.1 (stable) + 2026.12.1-beta.4*

---

## What Shipped

**Scale:** This digest closes a ~6-month gap: 3,466 commits, 3,184 merged PRs, 180 contributors across the OpenClaw project.

| Version | Date | Headline |
|---------|------|----------|
| 2026.6.1 | Jun 3 | Tokenjuice and GitHub Copilot runtime moved to official plugin distribution |
| 2026.7.1 | Jul 13 | Control UI overhaul; iOS/Android/macOS updates; GPT-5.6 compatibility |
| **2026.8.1 / 2026.8.2** | Aug | "OpenClaw 2.0" agent harness upgrade — session visibility model, bounded resource use, failed-update recovery, consent-gated plugin updates |
| 2026.9.2 | Sep | LLM support: OpenAI GPT-6 Astra, Meta Muse Spark 1.3 |
| 2026.9.7 | Sep | OpenAI Agents API + Sign in with ChatGPT (Beta) |
| 2026.11.13 | Dec 1 | Last stable before the December release train |
| **2026.12.1** | Dec 2 | Current stable; Android/Gateway fully decoupled distribution |
| 2026.12.1-beta.3 | Nov 30 | Gateway crash-loop safe mode; fork compaction isolation |
| **2026.12.1-beta.4** | Dec 2 | Queue preservation across restarts; automation retry with rate-limit respect |

---

## What's Notable

### 1. Gateway restart with message queue preservation (beta.4)
Accepted messages now stay queued across graceful Gateway restarts. Channel turns can continue after a scheduled account reconnect. Previously, an in-flight message during a restart was dropped silently.

### 2. Bounded resource parsing for MCP/HTTP (2026.8.2)
MCP HTTP responses and SSE events are now size-checked before parsing. This prevents a misbehaving tool or oversized upstream payload from causing unbounded memory growth in the agent harness.

### 3. Context compaction isolation (beta.3)
Claude forks and their compaction runs stay scoped to their own context — they no longer bleed into the parent chat history. The pattern explicitly separates `fork.compaction` state from `parent.context`.

### 4. Cron one-shot retry with rate-limit awareness (beta.4)
One-shot automation retries now survive pause/resume cycles and wait for the LLM provider's rate-limit reset before retrying rather than backing off on a fixed interval. Consecutive-error state is respected.

### 5. Session visibility model + cross-session identity (2026.8.2)
Unsandboxed sessions can now see peer sessions of the same agent (`tools.sessions.visibility`). Forwarded/routed messages render with source-session links and sending-agent identity, enabling traceable inter-agent communication.

---

## What We Can Use in Lexicon

Ranked by value/effort. All file paths verified to exist under `src/`.

| # | Pattern | Value | Effort | File(s) |
|---|---------|-------|--------|---------|
| 1 | **Queue drain before shutdown** | HIGH | LOW | `src/engine/queue.py` |
| 2 | **Bounded tool response size** | HIGH | LOW | `src/engine/runner.py` |
| 3 | **Cron retry with rate-limit backoff** | MEDIUM | MEDIUM | `src/cron/scheduler.py` |
| 4 | **Compaction scope isolation check** | MEDIUM | LOW | `src/engine/context/compactor.py` |
| 5 | **Cross-session message identity** | LOW | HIGH | `src/engine/tools/route_to_agent.py` |

### Detail

**1. Queue drain before shutdown** (`src/engine/queue.py:154`)
`CommandQueue.stop()` currently cancels debounce tasks immediately — any messages that have been enqueued but whose debounce timer hasn't fired yet are silently dropped. OpenClaw beta.4 preserves these by flushing queued messages before returning from the graceful-stop path. In Lexicon, adding a drain pass over `self._session_queues` before the cancellations in `stop()` would prevent message loss on Gateway restarts.

**2. Bounded tool response size** (`src/engine/runner.py`)
Lexicon's runner passes tool call responses directly into context without size-checking. OpenClaw 2026.8.2 added a check before parsing any MCP HTTP response or SSE event. A simple max-bytes guard on tool output strings in the runner would prevent a malformed or adversarially large tool response from blowing up context.

**3. Cron retry with rate-limit backoff** (`src/cron/scheduler.py:218`)
`CronScheduler._execute_job()` records `consecutive_errors` but has no retry logic — a failed job waits until its next scheduled fire. OpenClaw beta.4 adds per-job retry with backoff that checks the provider's `Retry-After` header before re-enqueuing. Adding an optional `max_retries` + `retry_backoff_seconds` to `CronJob` and honoring it in `_execute_job` would match this.

**4. Compaction scope isolation** (`src/engine/context/compactor.py`)
OpenClaw beta.3 explicitly scopes compaction to the originating session, preventing a fork's compaction from touching parent context. Worth auditing `compactor.py` to confirm Lexicon's compaction is already session-scoped — this is a correctness check as much as a feature port.

**5. Cross-session message identity** (`src/engine/tools/route_to_agent.py`)
Messages routed via `route_to_agent` currently arrive without provenance. OpenClaw 2026.8.2 added `source_session` and `sending_agent` metadata to forwarded messages. Useful for multi-agent debugging but high effort for marginal benefit at Lexicon's current scale.

---

## My Picks

**Spike 1 — Queue drain on shutdown** (`src/engine/queue.py:154`)
Single-method change, prevents silent message loss on any Gateway restart or deploy. High confidence, low risk, directly observable benefit. Start here.

**Spike 2 — Bounded tool response size** (`src/engine/runner.py`)
Defensive hygiene. As Lexicon adds more external tools (web_search, rss_fetch, paper_fetch), unbounded response ingestion becomes a real attack surface. A one-line guard now costs nothing; retrofitting it after an incident costs more.
