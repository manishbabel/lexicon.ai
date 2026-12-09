# OpenClaw Watch — 2026-12-09

## What shipped

| Version | Date | Type | Headline |
|---|---|---|---|
| 2026.9.6 | 2026-09-24 | Stable | macOS crash-at-launch hotfix, minor process cleanup |
| 2026.10.35 | 2026-12-06 | Extended-stable patch | Gateway crash recovery, cron watcher resilience, orphaned-process cleanup |
| 2026.11.3 | ~Nov 2026 | Stable | Security credential scoping, child-task handoff, cron resilience, subagent stream control |
| 2026.12.2–12.5 | 2026-12-03–08 | Stable | Session-scoped tool permissions, Gateway TLS continuity, context engine long-session fixes |
| 2026.12.6 | 2026-12-09 | Stable (latest) | Incremental stability; full notes not yet indexed |
| 2026.12.6-beta.3 | 2026-12-08 | Beta (latest) | Chat state survives restarts, ACP permission enforcement, Ollama failover, context compaction |

**Previous state:** 2026.5.27 stable / 2026.5.28-beta.2 (last checked 2026-09-23)

---

## What's notable

### 1. Secret isolation for spawned processes (2026.11.3)
Managed signal daemons and bundled language servers no longer inherit unrelated Gateway secrets. Plugin results and transport hooks are scoped to their connection credentials and provider origin. Inline environment credentials are redacted from configuration reads; reflected credentials are stripped from error messages.

**Why it matters:** OpenClaw treats each spawned subprocess as an untrusted boundary — secrets flow in explicitly rather than through ambient environment inheritance.

### 2. Session-scoped tool permissions (2026.12.5)
Tool permissions now follow the session object for Gateway requests, MCP Apps, ACP agents, and phone calls. Resetting a session also clears its public links.

**Why it matters:** Permissions are attached to the session lifecycle rather than the request handler, preventing permission bleed between concurrent sessions.

### 3. Cron storage failure resilience (2026.11.3 + 2026.10.35)
Queued cron storage failures no longer cause the Gateway to exit. One-time watchers stay armed when a required delivery fails. Successful child handoffs no longer time out waiting on the scheduler.

**Why it matters:** Treats the job store as a flaky dependency — the scheduler keeps running in degraded mode rather than taking the whole process down.

### 4. Child task cancellation + clean handoff (2026.11.3)
A parent task can hand off to replacement work after cancelling a child, without the cancelled child's completion receipt blocking the handoff. Unanswered tool failures are reported rather than silently ending the turn as a success.

**Why it matters:** Enables reliable orchestration patterns where a task can be superseded mid-flight without orphaning state or stalling the queue.

### 5. Gateway crash recovery and orphan cleanup (2026.10.35)
Gateway reports crashes after automatic restarts and cleans up orphaned Gateway and Codex processes when their owner exits. Healthy Gateways pass verification after protocol changes.

**Why it matters:** Defensive posture for process lifecycle — restarts are observable and leftover processes are reaped rather than silently accumulating.

---

## What we can use in Lexicon

Ranked by value/effort (highest value first):

| # | Pattern | Value | Effort | Lexicon target file(s) |
|---|---|---|---|---|
| 1 | **Credential redaction from logs/errors** | High | Low | `src/engine/llm/provider.py`, `src/engine/llm/router.py` |
| 2 | **Secret isolation for spawned subprocesses** | High | Low–Med | `src/engine/runner.py`, `src/engine/runtime.py` |
| 3 | **Cron storage failure resilience** | Medium | Low | `src/cron/store.py`, `src/cron/scheduler.py` |
| 4 | **Session-scoped tool permissions** | High | Medium | `src/gateway/session.py`, `src/gateway/router.py` |
| 5 | **Child task cancellation + handoff** | Medium | High | `src/engine/orchestrator.py`, `src/engine/queue.py` |

### Detail

**1. Credential redaction** (`src/engine/llm/provider.py`, `src/engine/llm/router.py`)
Lexicon's LLM providers currently log provider responses and may surface raw errors to callers. Add a filter pass on any string that leaves the LLM subsystem (errors, debug logs, structured responses) to strip values matching known credential patterns (bearer tokens, API keys). Low blast radius, high security value.

**2. Secret isolation for runner** (`src/engine/runner.py`, `src/engine/runtime.py`)
Lexicon's `runner.py` launches tool subprocess calls and hooks. If it passes `os.environ` unfiltered, spawned tools see all secrets in the parent process. Scope the env explicitly: allowlist variables the tool actually needs rather than inheriting the full environment.

**3. Cron store resilience** (`src/cron/store.py`, `src/cron/scheduler.py`)
Wrap writes in `src/cron/store.py` with a try/except that logs the failure and continues rather than propagating the exception to the scheduler loop. Add a rearm path in `src/cron/scheduler.py` for one-shot jobs that fail to deliver: mark them pending rather than consumed.

**4. Session-scoped permissions** (`src/gateway/session.py`, `src/gateway/router.py`)
Lexicon's `gateway/router.py` dispatches requests. If per-request tool permission checks are resolved outside the session object, they can bleed across concurrent sessions that share the same user context. Move permission resolution into `gateway/session.py` and pass the resolved set through the request lifecycle.

**5. Child task handoff** (`src/engine/orchestrator.py`, `src/engine/queue.py`)
When `orchestrator.py` cancels a subtask and immediately queues a replacement, the cancelled task's completion callback can race the new task's start. Add a cancel-acknowledged barrier: the replacement is not dequeued until the cancelled task's slot is confirmed closed.

---

## My picks for what to spike next

**Spike 1 — Credential redaction (1–2 days):** Easiest win. Add a `scrub_secrets()` utility that any provider, router, or error path can call before surfacing strings outside the LLM subsystem. Start with `src/engine/llm/provider.py` base class and `src/engine/llm/router.py` error handler.

**Spike 2 — Cron store resilience (half day):** `src/cron/store.py` write paths almost certainly lack fault tolerance given their current structure. Wrapping them defensively and adding a rearm path in the scheduler is a small, safe change with real reliability upside for scheduled agents.

Both spikes are independent and can run in parallel.
