# OpenClaw Watch — 2026-12-17

**Covers:** 2026.5.27 → 2026.12.14 (stable) · 2026.5.28-beta.2 → 2026.12.15-beta.3 (beta)

---

## What shipped

| Version | Date | Type | Headline |
|---------|------|------|----------|
| 2026.12.14 | 17 Dec 2026 | **Stable (Latest)** | 162 commits, 121 PRs, 49 contributors; gateway session-store scalability + three security hardening changes |
| 2026.12.15-beta.3 | 17 Dec 2026 | Beta | Scheduler idempotency fix; model-runtime association preserved on model switch |
| 2026.12.15-beta.2 | 16 Dec 2026 | Beta | Scheduled jobs report results back to originating chat; untrusted-content flag on forwarded notifications |
| 2026.12.15-beta.1 | 15 Dec 2026 | Beta | Mid-turn agent steering; local model download from settings |
| 2026.12.13 | 16 Dec 2026 | Stable | Gateway-only extended-stable release (precedes 2026.12.14) |

Intervening stable releases (2026.5.28 → 2026.12.12) shipped incremental fixes; no additional architectural patterns beyond those captured below were identified in available release notes.

---

## What's notable

### 1. Sandbox agent isolation (security)
`2026.12.14` — Sandboxed agents are now blocked from executing host commands through workspace settings. Previously, a workspace `.env` or config file could grant a sandboxed agent elevated access; that path is now rejected at the runtime boundary. The companion fix removes the conversation transcript from command-review prompts, shrinking the blast radius of a compromised review step.

### 2. Scheduled job result routing (scheduling)
`2026.12.15-beta.2` — Cron/watcher jobs running inside a named session now send their result *and* failure alerts back to the chat where the schedule was created. This closes a feedback gap where scheduled work could fail silently if no subscriber was polling. The fix also eliminates double-fire when a one-time watcher is edited while in-flight (`beta.3`).

### 3. Channel content trust marking (channels / security)
`2026.12.15-beta.2` — Notifications forwarded from external channels (e.g., push notifications relayed to an agent) are now explicitly marked as untrusted before being handed to the runtime. This separates trusted tool-call results from untrusted ambient channel traffic at the protocol layer.

### 4. Lazy session-store scan on gateway startup (memory / performance)
`2026.12.14` — Gateways with large session histories no longer rescan the full session list on every page-load at startup. The fix implies a lazy or indexed load strategy — worthwhile for any long-lived Gateway holding many sessions.

### 5. Mid-turn agent steering (runtime)
`2026.12.15-beta.1` — Corrections or redirects sent *while* an ACP agent is running can be received and acted on mid-turn if the agent opts in. This requires the runtime to hold an inbound message queue alongside the executing turn rather than dropping corrections until the turn completes.

---

## What we can use in Lexicon

Ranked by **value / effort** (High/Medium/Low). All file paths verified against `src/`.

### Tier 1 — Spike now

| # | Pattern | Value | Effort | Lexicon files |
|---|---------|-------|--------|---------------|
| 1 | **Sandbox command-execution block** — reject any tool or workspace config that would let a sandboxed agent call host commands | High | Low | `src/engine/runtime.py`, `src/engine/orchestrator.py` |
| 2 | **Cron result routing to originating session** — after a scheduled job completes or errors, enqueue a summary message back to the session that registered the job | High | Low | `src/cron/scheduler.py`, `src/gateway/session.py` |
| 3 | **Untrusted-content flag for channel-sourced input** — tag messages arriving from `src/gateway/router.py` with a trust level before they reach `src/engine/runtime.py` | High | Low | `src/gateway/protocol.py`, `src/gateway/router.py`, `src/engine/runtime.py` |

### Tier 2 — Worth a card

| # | Pattern | Value | Effort | Lexicon files |
|---|---------|-------|--------|---------------|
| 4 | **Lazy session-store load on gateway start** — index sessions on first access rather than scanning all on startup | Medium | Low | `src/engine/memory/manager.py`, `src/gateway/server.py` |
| 5 | **Mid-turn steering via inbound queue** — runtime checks an async queue for steering messages at yield points | Medium | High | `src/engine/runtime.py`, `src/engine/runner.py`, `src/engine/queue.py` |

---

## My picks

**Spike #1 — untrusted-content flag** (`src/gateway/protocol.py` → `src/engine/runtime.py`): one enum field on the message type, propagated through `src/gateway/router.py`. Near-zero risk, immediate security value, and forces an explicit audit of every inbound path.

**Spike #2 — cron result routing** (`src/cron/scheduler.py`): scheduler already holds a session reference on job registration (or can). Adding a post-run callback that pushes a compact result/error back to `src/gateway/session.py` closes the silent-failure gap without touching the runtime at all.

**Hold** mid-turn steering until the ACP steering spec stabilises in a stable release.
