# OpenClaw Watch — 2026-12-13 (Aug–Dec Catchup)

**Period covered:** 2026-05-27 baseline → 2026-12-13  
**Stable:** 2026.12.10 (Dec 10, 2026)  
**Beta:** 2026.12.12-beta.2 (Dec 12, 2026)

---

## What Shipped

| Version | Date | Headline |
|---------|------|---------|
| 2026.8.1 | Aug 30, 2026 | Major architecture release: Swarm, Dreaming, Fleet, A2A 1.0, self-learning |
| 2026.9.6 | Sep 23, 2026 | Maintenance; dreaming deferred while scheduling disabled; macOS crash fix |
| 2026.10.1 | Oct 2026 | Memory/skill file watching moved to 30s polling (env-var-tunable) |
| 2026.11.5 | Nov 2026 | Knowledge Scribes: learn from conversations once or on a schedule |
| 2026.11.10 | Nov 2026 | Reduced memory held by live skill search catalogs across sessions |
| 2026.12.6 | Dec 6, 2026 | Scheduled automations read large checkpoints in full; per-turn skill list refresh |
| 2026.12.10 | Dec 10, 2026 | _(Latest stable)_ Persistent reasoning for GPT-6.3 Astra; model/provider housekeeping |
| 2026.12.12-beta.2 | Dec 12, 2026 | _(Latest beta)_ Idle compaction on by default; chat recovery during graceful restarts |

The 2026.8.1 release is the architectural anchor for this period. Everything from 2026.9.x onward is incremental on its foundations.

---

## What's Notable

### 1. Background Memory Consolidation ("Dreaming") — v2026.8.1
OpenClaw added a background async job that consolidates episodic memories between turns rather than at summarisation time. It runs on a configurable schedule (or when idle), writes a "Dream Diary" of consolidated entries, and can be paused. When scheduling is disabled the dreaming job is queued for later rather than dropped (v2026.9.6). This decouples memory hygiene from the hot path.

### 2. Knowledge Scribes: Scheduled Conversation Learning — v2026.11.5
A cron-driven learner that scans recent conversation transcripts for patterns, decisions, or facts worth persisting. Can run once on demand or on a schedule tied to an existing automation. Skills/facts it discovers pass through an approval flow before being written to memory.

### 3. Bounded Subagent Concurrency ("Swarm") — v2026.8.1
OpenClaw introduced a bounded pool of parallel subagent slots (CPU-count × factor, clamped 8–16). Subagents in the pool share workspace access but have independent context. The pattern replaces ad-hoc "fire-and-forget" delegations with a managed pool that back-pressures when saturated.

### 4. Idle Compaction as Default — v2026.12.12-beta.2
Compaction (LLM-based context summarisation) previously triggered only on overflow (message count / token headroom). OpenClaw made it also fire on idle — when a session is quiet for a configurable period — keeping the context window lean before the next burst. The beta also adds graceful-restart recovery so in-flight turns aren't lost on process termination.

### 5. Per-Turn Skill List Refresh — v2026.12.6
OpenClaw fixed a bug where the skill catalog injected into the system prompt was the index from the _previous_ turn, so a skill added or modified mid-session wasn't visible until two turns later. The fix snapshots the catalog at turn start, not at session start.

---

## What We Can Use in Lexicon

Ranked by value/effort. All file paths verified to exist in this repo.

| # | Pattern | Value | Effort | Key file(s) |
|---|---------|-------|--------|-------------|
| 1 | **Per-turn skill list refresh** | High | Low | `src/engine/skills.py` |
| 2 | **Background memory dreaming** | High | Medium | `src/engine/memory/episodic.py`, `src/cron/scheduler.py` |
| 3 | **Idle compaction trigger** | Medium | Low | `src/engine/context/compactor.py` |
| 4 | **Bounded subagent concurrency (Swarm)** | Medium | Medium | `src/engine/orchestrator.py`, `src/engine/runner.py` |
| 5 | **Scheduled conversation learning** | Medium | Medium-High | `src/cron/scheduler.py`, `src/engine/memory/short_term.py` |

### Detail

**1. Per-turn skill list refresh** (`src/engine/skills.py`)  
Lexicon's skill registry uses `watchfiles` for hot-reload but the index rebuild is event-driven from the filesystem watcher. If the registry object is passed by reference into `AgentRuntime` at session start and not re-read each turn, stale entries will persist. Verify that the catalog injected into the system prompt is fetched from the registry _after_ any pending watchfiles events have flushed — not from a snapshot taken at session start. Low-effort: add a `flush_pending_reloads()` call or a turn-start snapshot gate in the runtime loop.

**2. Background memory dreaming** (`src/engine/memory/episodic.py`, `src/cron/scheduler.py`)  
Lexicon's `EpisodicMemory` stores entries as JSONL but has no consolidation pass. Long-running installs accumulate unbounded episodic logs. Add a "system" job type (the scheduler already supports it at `src/cron/scheduler.py`) that runs `EpisodicMemory.consolidate()` nightly — grouping entries older than 7 days into summaries via the existing `Compactor` / LLM provider path. The Dream Diary analogue could be a summary entry with `type=dream` in the JSONL.

**3. Idle compaction trigger** (`src/engine/context/compactor.py`)  
Lexicon's `Compactor` fires only when messages exceed `COMPACTION_THRESHOLD = 0.85` of budget. Add a second trigger: if a session has been idle for N seconds (configurable, default 120s) and the context is above a lower watermark (e.g. 0.5), compact proactively. This keeps the context window cheap before the next burst. The idle detection hook can sit in `src/engine/runtime.py` or `src/gateway/session.py`.

**4. Bounded subagent concurrency** (`src/engine/orchestrator.py`, `src/engine/runner.py`)  
Lexicon's orchestrator creates a fresh `AgentRuntime` per delegation with no pool cap. If multiple subagents are spawned in parallel (e.g. via `route_to_agent` called in a loop), there is no back-pressure. Wrap `src/engine/orchestrator.py`'s delegation path with an `asyncio.Semaphore(n)` where `n = min(16, max(8, cpu_count()))`. This is a low-disruption change confined to the orchestrator.

**5. Scheduled conversation learning** (`src/cron/scheduler.py`, `src/engine/memory/short_term.py`)  
Requires more design: a transcript scanner, an LLM-based extractor, and an approval flow. Worth a dedicated spike once items 1–3 are landed. The scaffold is the scheduler's `"system"` job type calling a new `src/engine/memory/learner.py` module.

---

## Picks for Spike Next

**Spike A — Skill list freshness audit** (1–2 hours)  
Read `src/engine/skills.py` and `src/engine/runtime.py` together. Confirm the index snapshot is taken at turn start, not session start. If stale, the fix is a one-liner in the runtime loop. Highest confidence / lowest risk.

**Spike B — Episodic memory dreaming job** (half-day)  
Add a `"dream"` system job in `src/cron/defaults.py` that calls a new `EpisodicMemory.consolidate()` method. Use the existing `Compactor` for summarisation and the existing `CronStore` for persistence. Negligible runtime impact (runs nightly, skips if scheduling is paused, same guard as v2026.9.6).
