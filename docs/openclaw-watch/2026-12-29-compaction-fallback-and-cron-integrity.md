# OpenClaw watch — 2026-12-29

Sources: github.com/openclaw/openclaw/releases (itemized notes only available for the betas; 2026.12.22 / 2026.12.23 pages list no change list). releasebot.io is blocked by the session network policy.

## What shipped
- **2026.12.23** stable (29 Dec) — 209 commits, no itemized notes on the page.
- **2026.12.22** stable (28 Dec).
- **2026.12.24-beta.3** (28 Dec), **beta.2** (28 Dec), **beta.1** (25 Dec) — notes below.
- Headlines: summarization falls back to other models on rate limit; queued messages survive outages >10 min; a denied command no longer counts as a successful scheduled run; access rechecked before queued messages run; background/cron runs follow the same tool policy as normal messages; plugin/skill requests show an install card rather than auto-installing; memory skips replies flagged as containing untrusted web text; rollback restores HEARTBEAT.md; resume after idle workspace removal; Tool Search per agent.

## What's notable
1. **Compaction model fallback** on rate limits (#231370).
2. **Cron run integrity**: denied command != success (#232793); CLI warns when scheduling is off.
3. **Policy parity for background work**: cron/background results use the same tool settings as interactive.
4. **Memory taint**: untrusted-web-text replies are excluded from memory writes.
5. **Durable outbound queue** across outages, with access recheck at send time.

## What we can use in Lexicon (value/effort ranked)
1. **Compaction fallback chain** — high/low. `src/engine/context/compactor.py` (summarization) + `src/engine/llm/router.py` (model routing).
2. **Cron success semantics** — high/low. `src/cron/scheduler.py` sets `last_status = "success"` (line ~213); ensure tool denials/errors inside a run map to `error`.
3. **Untrusted-content flag excluded from memory** — med/med. `src/engine/memory/manager.py`, fed by `src/engine/tools/web_search.py` / `rss_fetch.py` outputs.
4. **Tool policy parity for cron runs** — med/low. `src/cron/scheduler.py` vs `src/engine/runner.py`.
5. **Install-card for skill requests (no auto-install)** — low/med. `src/engine/skills.py`, `workspaces/chief/skills`.

## My picks to spike next
- #1 (compaction fallback) and #2 (cron status integrity): small, concrete, and both guard against silent failure.
