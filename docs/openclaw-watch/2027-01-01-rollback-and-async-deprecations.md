# OpenClaw watch — 2027-01-01

Baseline in `state.json` was 2026.5.27 / 2026.5.28-beta.2 (no baseline digest exists in the repo). Sources reached: github.com/openclaw/openclaw release pages. `docs.openclaw.ai` and releasebot were **not reachable** from the session (network policy), so detail below comes from GitHub release pages only; 2026.12.26 has no feature list there.

## What shipped

| Version | Date | Notes |
|---|---|---|
| v2026.12.26 (Latest) | 2027-01-01 | 106 commits; no feature list on the GitHub page. Mostly ~50 plugin-SDK deprecations (sync -> async APIs), deadline 2026-12-31. |
| v2026.12.25 | 2026-12-31 | 189 commits; deprecation list only. |
| v2026.12.24 | 2026-12-31 | Rollback-safe upgrades, Knowledge page versioning, install cards for plugins/skills, `sessions_create` takes `projectId` not `cwd`. |
| v2026.11.36 | 2026-12-31 | Gateway-only "extended-stable" (LTS-like): late-Nov code + security/reliability fixes. |
| v2026.12.24-beta.3 | n/a | Newest beta seen (no notes available). |

## What's notable

1. **Upgrade rollback preserves state.** A failed upgrade rolls back while keeping chats and restoring `HEARTBEAT.md`.
2. **Cron correctness.** Denied commands are no longer reported as successful after a retry/fallback; cancelled queued messages stay cancelled across restarts.
3. **Install review.** Plugin/skill installs show a card up front; plugins declare website/privacy/terms and can be filtered by capability.
4. **Long-chat resilience.** Chats continue when history/summary requests are too large; retries keep recent tool results.
5. **Projects over cwd.** Sessions are bound to a `projectId` instead of a raw working directory (raw `cwd` rejected). Also a per-agent Tool Search toggle.

## What we can use in Lexicon (value/effort ranked)

| # | Idea | Value | Effort | Where (verified) |
|---|---|---|---|---|
| 1 | Job-result honesty: a cron run whose tool call was denied must not record success after retry/fallback | High | Low | `src/cron/scheduler.py`, `src/cron/store.py` |
| 2 | Long-context degrade path: on oversize history/summary, retry with truncated history but keep the latest tool results | High | Med | `src/engine/runner.py`, `src/engine/context/`, `src/engine/memory/short_term.py` |
| 3 | Persist cancelled/queued state across restarts | Med | Low | `src/engine/queue.py` |
| 4 | Skill/tool manifest review step (declared capabilities shown before enabling) | Med | Med | `src/engine/skills.py`, `src/engine/tools/registry.py` |
| 5 | Bind sessions to a workspace id rather than a path | Low | Med | `src/engine/workspace.py`, `src/gateway/session.py` |

Note: there is no `src/engine/heartbeat.py` in the repo (the watch prompt assumes one); heartbeat-like scheduling lives in `src/cron/`. A HEARTBEAT.md-restore-on-rollback idea has no direct target yet.

## Picks to spike next

1. **#1** — audit `src/cron/scheduler.py` for status recording after retry/fallback; add a test. Small, likely a real bug class.
2. **#2** — add an oversize-context fallback in `src/engine/runner.py`.
