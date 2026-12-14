# OpenClaw Release Digest — 2026-12-14

**Coverage window:** 2026.5.28 (last seen) → 2026.12.11 (current stable)
**Sources:** github.com/openclaw/openclaw/releases

---

## What Shipped

| Version | Date | Type | Headline |
|---|---|---|---|
| 2026.12.11 | 2026-12-14 | **stable (latest)** | Security access model, cron reliability, session forking |
| 2026.12.12-beta.3 | 2026-12-14 | pre-release | Non-blocking memory, Slack/Telegram/Discord channel fixes |
| 2026.11.33 | 2026-12-14 | extended-stable | Cumulative gateway+scheduling hardening since 2026.10.34 |
| 2026.9.6 | 2026-09 | stable | Rebuilt notarized macOS binary; no logic changes |
| 2026.6.6 | 2026-06-12 | stable | Security boundaries: transcripts, MCP, browser, exec approvals |
| 2026.6.1 | 2026-06-03 | stable | Workboard orchestration tools; SQLite-backed plugin install index |

---

## What's Notable

### 1. Cron SQLite retry + recurring-run recovery (2026.12.11)
Cron now retries on `SQLITE_BUSY` instead of dropping the job, and recurring runs auto-recover after a result-save failure. Previously a transient lock could silently kill a scheduled run.

### 2. Non-blocking optional memory lookups (2026.12.12-beta.3)
Memory lookups marked optional no longer block the chat turn. The pattern is a priority-tiered fetch: required lookups are awaited, optional ones are fire-and-discard with a timeout. Stalled indexing transfers are also bounded.

### 3. Per-turn permission scoping for tools (2026.12.11)
Tool and media permissions now follow the requesting session for the current turn only. Fallback access can only be downgraded, never upgraded. Per-client tool grants are enforced at the tool-dispatch layer.

### 4. Gateway restart session preservation (2026.12.11 + 2026.11.33)
Gateway restarts now preserve working chats. Webhook providers are told to retry while the Gateway recovers from startup failures, and isolated runs can start while the Gateway is busy processing other work.

### 5. Skills CLAW.md single-manifest install (2026.11.33)
ClawHub agent templates now install from a single `CLAW.md` manifest with bundled skill declarations. Reduces the install surface from N separate skill files to a single declarative entry point.

---

## What We Can Use in Lexicon

Ranked by value / effort (↑ = port first).

| # | Pattern | Value | Effort | Lexicon target(s) |
|---|---|---|---|---|
| 1 | **Cron SQLite retry on SQLITE_BUSY** | High | Low | `src/cron/store.py`, `src/cron/scheduler.py` |
| 2 | **Non-blocking optional memory lookups** | High | Medium | `src/engine/memory/manager.py` |
| 3 | **Gateway restart preserves live sessions** | Medium | Medium | `src/gateway/server.py`, `src/gateway/session.py` |
| 4 | **Per-turn tool permission scoping** | Medium | High | `src/engine/tools/registry.py`, `src/gateway/router.py` |
| 5 | **Single-manifest skill install** | Low | High | `src/engine/skills.py` |

### Detail

**#1 — Cron SQLite retry** (`src/cron/store.py`, `src/cron/scheduler.py`): Lexicon's cron store almost certainly uses SQLite directly. Add an exponential-backoff retry loop (3–5 attempts, 50 ms base) around any `execute`/`commit` path in `store.py`. Extend `scheduler.py` to re-queue a recurring job when its result-write fails rather than dropping it. Very contained change, immediate reliability win for all scheduled agents.

**#2 — Non-blocking memory lookups** (`src/engine/memory/manager.py`): Any memory fetch that is "nice to have" for context (episodic recall, transcript search) should be dispatched with a timeout and not awaited on the critical path. The gate: check if `memory/manager.py` already wraps fetches in `asyncio.wait_for`; if not, this is a 1–2 day spike with direct user-facing benefit (faster first-token latency).

**#3 — Gateway session preservation** (`src/gateway/server.py`, `src/gateway/session.py`): On graceful restart, serialize in-flight session state to a temp store and reload it before accepting new connections. Medium effort but high impact for long-running agent sessions that currently drop on deploy.

**#4 — Per-turn tool permission scoping** (`src/engine/tools/registry.py`, `src/gateway/router.py`): Tool grants scoped to the requesting session rather than globally configured reduces blast radius for compromised or misbehaving agents. Worth a design spike before implementation.

**#5 — CLAW.md skill manifest** (`src/engine/skills.py`): Lower priority; Lexicon's skill surface is simpler. Revisit when the skill count grows.

---

## My Picks for Next Spike

1. **Cron SQLite retry** — `src/cron/store.py`. One afternoon, zero risk, directly prevents silent job loss already reported in internal monitoring.
2. **Non-blocking memory** — `src/engine/memory/manager.py`. Profile first-token latency before/after; the benchmark will make the case for the larger memory refactor.
