# OpenClaw watch — 2026-12-24: restart recovery & automation safety

## What shipped
- **2026.12.19** (stable, 23 Dec): 295 commits / 273 PRs / 98 contributors. GitHub page gives no highlights; full notes at docs.openclaw.ai/releases/2026.12.19 (not fetched).
- **2026.12.21-beta.1** (22 Dec): OpenClaw ID v2, Side Chat, remote chats on paired devices/cloud workers, automation pause/resume, Claude defaults to Opus 5.6, live video on mobile.
- **2026.12.21-beta.2** (23 Dec): upgrade-rollback keeps chats readable; inbound messages saved right after restart; smaller `openclaw.json` no longer overwrites a newer valid edit.
- **2026.12.21-beta.3** (24 Dec): shell approvals cover standalone assignments/arithmetic loops; read-only requests stay read-only across Gateway restarts; interrupted turns can resume after restart.

Sources: GitHub releases pages. releasebot.io is not reachable (network policy).

## What's notable
1. **Restart recovery**: interrupted turns resume; independent interrupted turns recover concurrently; runs don't repeat writes they already reported; stopped automations stay stopped.
2. **Automation hygiene**: pause/resume per chat; alert delivery results persist across reloads, retry after quiet hours, no duplicates; edits that remove a required tool are rejected.
3. **Context handling**: summarize history before it falls out of context; keep the memory-flush prompt out of the transcript; scale handoff size to destination model context.
4. **Provider routing**: honor backup models, switch sooner on connect failure, retry once at the provider's stated rate-limit reset time.
5. **Tool-scoped conditions**: automation conditions run only with tools allowed for that run.

## What we can use in Lexicon (value/effort)
| Rank | Idea | Value | Effort | Where |
|---|---|---|---|---|
| 1 | Persist in-flight turn state; resume/skip already-reported writes on restart | High | Med | `src/engine/runner.py`, `src/engine/queue.py`, `src/gateway/session.py` |
| 2 | Cron: persist delivery results, retry after quiet hours, dedupe | High | Low-Med | `src/cron/scheduler.py`, `src/cron/store.py` |
| 3 | Summarize history pre-eviction; scale to model window | Med | Low | `src/engine/context/compactor.py`, `src/engine/context/pruner.py` |
| 4 | Rate-limit-reset-aware retry + faster backup failover | Med | Low | `src/engine/llm/router.py` |
| 5 | Per-run tool allowlist validation on scheduled jobs | Med | Low | `src/cron/defaults.py`, `src/engine/tools/registry.py` |

## Picks to spike next
1. Turn-resume on restart (#1) — biggest reliability gain.
2. Cron delivery persistence (#2).
3. Rate-limit-reset retry in LLM router (#4) — small, self-contained.

Caveat: full 12.19 notes were not read; revisit docs.openclaw.ai/releases/2026.12.19.
