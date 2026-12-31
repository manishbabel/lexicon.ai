# OpenClaw watch — 2026-12-31

Note: no baseline digest (`2026-05-29-baseline.md`) exists in this repo, so this follows the requested structure. docs.openclaw.ai is outside the session network allowlist; notes below come from the GitHub releases page only. Releases 2026.12.18/.20/.21/.22 had title-only entries (unread), and the page was truncated at 100k of ~190k chars.

## What shipped
- **2026.12.24 stable (31 Dec)** — upgrade rollback keeps chats and restores HEARTBEAT.md; install card to review plugin/skill before install; Telegram one-time bot linking; cron "run now" fixes; remote-access changes no longer disrupt other sessions.
- **2026.12.24-beta.3 (28 Dec)** — scheduled run denied-command no longer reported as success after retry/fallback; subagent-running jobs no longer look stuck; Doctor repairs; credential redaction in diagnostics.
- **2026.12.24-beta.2 (28 Dec)** — Git plugin installs verify staged source against full requested commit ID; automations can list/stop running processes, deleting one kills its commands; saved automations drop revoked admin access.
- 2026.12.22 (title/search snippet only): rejects unverifiable Git installs of plugins/skills.

## What's notable
1. **Honest job outcomes**: a retry/fallback must not launder a denied command into "success".
2. **Cron job lifecycle owns processes**: list/stop running work; delete kills children.
3. **Supply-chain pinning**: installs verify exact commit ID; empty dirs/entrypoints rejected.
4. **Safe upgrade/rollback** preserving user state and heartbeat file.
5. **Revocation propagates**: revoked approval/admin stops pending messages and saved automations.

## What we can use in Lexicon (value/effort)
| # | Idea | Value | Effort | File |
|---|------|-------|--------|------|
| 1 | Record denied/failed outcome per attempt; don't mark job success after retry/fallback | High | Low | `src/cron/scheduler.py` (`_execute_job`) |
| 2 | Track and cancel in-flight job tasks on `remove_job`/`disable_job`; expose running list | Med | Low | `src/cron/scheduler.py`, `src/cron/store.py` |
| 3 | Validate skill dirs/entrypoints (reject empty) and surface a pre-load review | Med | Low | `src/engine/skills.py` (`_parse_skill_dir`) |
| 4 | Cancel pending messages when a session's approval is ended/paused | Low-Med | Med | `src/gateway/session.py` (`end_session`, `pause_session`) |

Not applicable: HEARTBEAT.md rollback (no `src/engine/heartbeat.py` and no HEARTBEAT file in repo).

## Picks to spike next
1. #1 — smallest change, real correctness gain for scheduled jobs.
2. #2 — pairs naturally with #1 in the same file.
