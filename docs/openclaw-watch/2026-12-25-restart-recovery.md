# OpenClaw watch — 2026-12-25

## What shipped
Last seen: stable 2026.5.27 / beta 2026.5.28-beta.2 (state.json was last checked 2026-09-23, so ~7 months of releases were skipped; no baseline digest exists).

- **Stable 2026.12.20** (2026-12-24): 171 commits / 156 PRs / 67 contributors. The GitHub release page links to the notes but carries no bullets, and docs.openclaw.ai is not reachable from this environment, so stable-specific details are unverified.
- **Beta 2026.12.21-beta.3** (2026-12-24): notes below come from the GitHub releases page.
- Other builds seen via search: 2026.12.18 (Opus/Sonnet shortcuts now point at 5.6), .15, .12, .9 (reliability/security, `openclaw doctor --fix` migrations).

## What's notable (beta.3)
1. **Restart-durable turns/queues**: interrupted turns resume after a Gateway restart; queued messages survive repeated restarts; turn settings persist; messages accepted during compaction/history repair still get replies.
2. **Approvals bound to program + script**; read-only stays read-only across restarts; work running under a user's permissions stops when access is lost.
3. **Scheduled-job ordering**: cron jobs process messages in order; one-time automations deliver late answers; chat shows when quiet background work is still running.
4. **Hooks/automations reject agent names that would silently resolve to a different agent** (fail loud on mis-routing).
5. **Context robustness**: rate limits no longer discard completed tool work; summaries sized to smaller model windows; heartbeats avoid re-caching the whole chat; skill usage counted so unused skills can be cleaned after 30 observed days.

## What we can use in Lexicon (value/effort ranked)
1. **Resume interrupted runs after restart** (high/medium) — persist pending/in-flight work and replay on boot: `src/engine/queue.py`, `src/engine/runner.py` (`handle_run`).
2. **Fail loud on unknown agent in cron/hooks** (medium/low) — `src/engine/runner.py` (`_resolve_agent`), `src/cron/scheduler.py` (`_execute_agent`).
3. **Ordered cron message processing + visible "still running"** (medium/low) — `src/cron/scheduler.py` (`_execute_job`).
4. **Keep completed tool results on LLM rate-limit errors; size summaries to model window** (medium/medium) — `src/engine/llm/router.py`, `src/engine/context/compactor.py`.
5. **Skill usage counters for pruning unused skills** (low/low) — `src/engine/skills.py`.
6. **Approval scoping for shell-type tools** (low/medium; only if Lexicon tools gain shell exec) — `src/engine/tools/registry.py`.

## My picks to spike next
- #1 (restart-resume of queued runs) — biggest reliability win for a live meeting copilot.
- #2 (strict agent resolution) — small, safe change.
