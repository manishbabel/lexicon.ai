# OpenClaw watch — 2026-12-23

Sources: github.com/openclaw/openclaw releases page, `CHANGELOG/2026.12.18.md` (first ~100k chars read; the rest was truncated). releasebot.io and docs.openclaw.ai are blocked by the session network policy. No baseline digest (`2026-05-29-baseline.md`) exists in the repo, so this follows the requested structure directly.

## What shipped
- **2026.12.18 stable** (22 Dec) and 2026.12.17 stable (21 Dec). Last-seen stable was 2026.5.27.
- **2026.12.21-beta.1** (22 Dec): Side Chat, per-chat pause/resume of automations, running chats on paired devices/cloud workers, default model Opus 5.6, remote key recovery.
- **2026.12.18-beta.3** (21 Dec): model quota fallback continuing from recorded tool results; overdue reminders no longer run twice after a Gateway restart.
- 12.18 headlines: recurring-task review (suggests improvements after 5 runs, user must approve), side questions (`/btw`, `/side`) that read the saved conversation but stay out of main history, agent templates (instructions + skills + scripts + routines, scripts enabled individually), command-approval notes (500 chars), per-account auth alerts, SQLite fixes (corrupt agent DB isolated at startup, diagnostics split into separate logs).

## What's notable
1. **Self-improving cron**: scheduled jobs are reviewed after N runs and improvements are proposed, never auto-applied.
2. **Side questions**: ephemeral Q&A branch that uses session context but does not pollute main history.
3. **Failure isolation**: a corrupt per-agent DB doesn't stop other agents from starting.
4. **Exactly-once reminders**: overdue jobs don't double-fire after a restart; scheduled dev updates pin their original commit.
5. **Portable agent templates**: instructions + skills + routines bundled; delivery targets and scripts are opt-in for the recipient.

## What we can use in Lexicon (value / effort)
| # | Idea | Value | Effort | Target file |
|---|------|-------|--------|-------------|
| 1 | Cron missed-run / restart dedupe (record last-fire, skip duplicates on `start()`) | High | Low | `src/cron/scheduler.py`, `src/cron/store.py` |
| 2 | Job review after N runs: summarize failures/latency from run history and propose edits to defaults | Med | Med | `src/cron/defaults.py`, `src/cron/scheduler.py` |
| 3 | Side-question mode: run an agent turn with the session context without writing to the transcript | Med | Med | `src/gateway/session.py`, `src/engine/runner.py` |
| 4 | Isolate a corrupt per-agent store at startup instead of failing everything | Med | Low | `src/engine/memory/manager.py`, `src/feedback/db.py` |
| 5 | Agent template export (AGENT.md/SOUL.md/skills bundle, opt-in scripts) | Low-Med | Med | `workspaces/chief/`, `src/engine/workspace.py`, `src/engine/skills.py` |

Note: `src/engine/heartbeat.py` named in the watch procedure does not exist; scheduling lives in `src/cron/`.

## My picks to spike next
1. Restart-safe, deduped cron execution (#1): small, fixes a real correctness class.
2. Per-store startup isolation (#4).
3. Side-question mode (#3) once #1 lands.
