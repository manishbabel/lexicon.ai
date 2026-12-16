# OpenClaw Watch — 2026-12-16 Digest

**Period:** 2026-09-24 → 2026-12-16  
**Previous stable:** 2026.5.27 | **Previous beta:** 2026.5.28-beta.2  
**Current stable:** 2026.12.13 | **Current beta:** 2026.12.15-beta.1

---

## What Shipped

| Version | Date | Headline |
|---------|------|----------|
| 2026.9.7 | Sep 2026 | OpenAI Agents API, Sign in with ChatGPT beta, performance under load |
| 2026.9.9 | Sep 2026 | Claude Haiku 5.5, GPT-6.1 Sol in Codex, update recovery |
| 2026.10.x | Oct 2026 | Installed-skill discovery, MCP Apps support, full backups, conversation continuation |
| 2026.11.5 | Nov 2026 | Requesty proxy integration for agent chats |
| 2026.11.10 | Nov 2026 | **Deep Research** with cited sources, bundled Knowledge memory plugin, browser tab handoff |
| 2026.12.1 | Dec 2026 | **Templates** (agent presets), task-scoped tool lookup, Gateway restart-resume scope, spawn ownership tracing, skills catalog redesign, plain-language schedule display |
| 2026.12.13 | Dec 2026 | Reliable messaging, safer credential/pairing handling, smoother Gateway + app updates |
| 2026.12.15-beta.1 | Dec 2026 | Agent delegation improvements, model downloads, clearer recovery tools |

---

## What's Notable

### 1. Task-Scoped Tool Lookup (2026.12.1)
Instead of making all tools visible in every turn, the agent now looks up only the tool instructions it needs for each specific task. Web and memory tools remain always-visible for local Ollama models. This reduces context bloat and speeds up task routing — an architectural pattern, not a hotfix.

### 2. Bundled Knowledge Memory Plugin (2026.11.10)
OpenClaw shipped a first-class **Knowledge** memory tier, bundled rather than optional, distinct from episodic/short-term memory. It's searchable and persistent. This establishes a four-tier memory model (working → knowledge → short-term → episodic) versus OpenClaw's previous two-tier approach.

### 3. Gateway Restart-Resume Scope (2026.12.1)
The `OPENCLAW_GATEWAY_RESTART_RESUME_SCOPE` env var controls whether in-flight turns auto-resume after a Gateway restart or crash. The pattern: record restart-resume intent per session before shutdown; suppress resume for supervisor-controlled restarts on demand. Also traces spawn ownership through child sessions so root conversations recover after crashes.

### 4. Deep Research with Citation Tracking (2026.11.10)
Multi-step research chains now attach cited sources to intermediate results. This is an orchestrator-level pattern: each sub-task accumulates references, and final output includes provenance. Notably paired with the Knowledge memory plugin for persistence.

### 5. Automation Schedule Human-Readable Display (2026.12.1)
Scheduled automations are now described in plain language with timezone. Under the hood this is a `describe()` method over APScheduler trigger metadata — a small but high-visibility UX pattern.

---

## What We Can Use in Lexicon

Ranked by value/effort. All file paths verified to exist under `src/`.

### #1 — Task-Scoped Tool Lookup
**Value:** High | **Effort:** Low  
**File:** `src/engine/tools/registry.py`  
Current `ToolRegistry` bulk-wires every tool into every runtime via `setup_tools`. Add a `filter_for_task(task_text: str) -> list[ToolDef]` method that scores `ToolDef.description` against the task description (keyword match or embedding cosine). The runner passes the user's input to this filter before wiring tools into `AgentRuntime`. Memory and web tools stay always-on. Expected win: fewer tokens in the tool-use system prompt, faster routing on constrained models.

### #2 — Knowledge Memory Layer
**Value:** High | **Effort:** Medium  
**Files:** `src/engine/memory/manager.py`, `src/engine/memory/` (new `knowledge.py`)  
`MemoryManager` already has 4 search sources (working, vault, short_term, episodic), but `vault` goes through QMD's hybrid BM25+vector search and is not writable at runtime. A `KnowledgeMemory` store (append-only JSONL of structured facts, 30-day TTL, keyword-indexed) would fill the gap: facts the agent learns during a session that persist but don't belong in the meeting-focused episodic store. Wire as a new `source: "knowledge"` in `RecallResult`.

### #3 — Gateway Restart-Resume Scope
**Value:** Medium | **Effort:** Medium  
**File:** `src/gateway/server.py`  
The FastAPI gateway creates services on startup but has no turn-state checkpoint or restart-resume logic. Add a lightweight session-state file (`~/.lexicon/gateway_state.json`) that records `{session_id, last_turn_id, resume: bool}` on each turn start, cleared on clean finish. On startup, check for unfinished turns and optionally re-enqueue them. Mirror `OPENCLAW_GATEWAY_RESTART_RESUME_SCOPE` as `LEXICON_GATEWAY_RESUME_ON_START` env var.

### #4 — Citation Accumulation in Orchestrator
**Value:** Medium | **Effort:** Medium  
**File:** `src/engine/orchestrator.py`  
Add a `citations: list[str]` field to the orchestrator's turn context. Tools in `src/engine/tools/` that perform web or vault lookups append their source URL/path. The final `AgentOutput` includes a `sources` field. Pairs naturally with `src/engine/memory/transcript_index.py` for grounding session summaries.

### #5 — Human-Readable Schedule Description
**Value:** Low | **Effort:** Low  
**File:** `src/cron/scheduler.py`  
The CronScheduler wraps APScheduler. Add a `describe_job(job_id: str) -> str` method that reads the APScheduler trigger's `.fields` (cron) or `.interval` (interval) and formats them in plain English with the configured timezone from `src/shared/config.py`. Surface via the `/health` or settings REST endpoint in `src/gateway/server.py`.

---

## My Picks for What to Spike Next

1. **Task-Scoped Tool Lookup** (`src/engine/tools/registry.py`) — Self-contained, no new deps, measurable impact on token usage. Spike: add `filter_for_task()` with a simple `difflib.SequenceMatcher` or `rapidfuzz` match against tool descriptions; always-on set = `{"web_search", "vault_read", "vault_write"}`. Measure system prompt token delta with/without on a sample session.

2. **Knowledge Memory Layer** (`src/engine/memory/`) — Lexicon's vault search is read-only at runtime; this is the missing write-back path for agent-discovered facts. Spike: `knowledge.py` as a thin JSONL store (same interface as `ShortTermMemory`), wired into `MemoryManager` as a fifth source between `working` and `vault`.

---

*Sources: GitHub openclaw/openclaw releases, Releasebot https://releasebot.io/updates/openclaw, raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.1.md*
