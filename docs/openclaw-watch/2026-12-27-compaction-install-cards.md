# OpenClaw watch — 2026-12-27

## What shipped
Source: github.com/openclaw/openclaw/releases (docs.openclaw.ai was blocked by the network policy, so per-area changelogs were not readable).

- **2026.12.21 (stable, 25 Dec):** 3,361 commits / 1,894 PRs / 157 contributors since the previous stable. The release page did not itemize changes, so none are claimed here.
- **2026.12.24-beta.1 (beta, 25 Dec):**
  - Failed-upgrade rollback keeps chats and restores `HEARTBEAT.md`.
  - Chat delivers the full answer after a partial send, plus files the agent revised after sending.
  - A conversation whose idle workspace was removed can resume on the next message or automation.
  - Knowledge page owners can diff and restore saved versions.
  - Telegram setup can link your own account to a new bot, with a group-message visibility choice.
  - Plugin and skill requests show an install card for review instead of installing automatically.
  - Long chats and forks no longer reload the full conversation after compaction.

## What's notable
1. **Install-card gate for skills/plugins** (security): agent-requested installs need human review.
2. **Compaction without full reload** (runtime/memory): long sessions and forks reuse compacted state.
3. **Resumable sessions after workspace GC** (runtime): workspace is recreated on demand.
4. **Heartbeat file survives rollback** (scheduling): `HEARTBEAT.md` is treated as state to preserve.
5. **Reliable delivery after partial sends** (channels).

## What we can use in Lexicon (value/effort, best first)
| # | Idea | Value | Effort | Lexicon file |
|---|------|-------|--------|--------------|
| 1 | Review gate before an agent-requested skill/tool is enabled | High | Low | `src/engine/skills.py`, `src/engine/tools/registry.py` |
| 2 | Persist compacted state so long sessions/forks don't replay the full transcript | High | Med | `src/engine/context/compactor.py`, `src/engine/memory/transcript_index.py` |
| 3 | Recreate a pruned workspace on the next message or cron run | Med | Low | `src/engine/workspace.py`, `src/cron/scheduler.py` |
| 4 | Complete the reply after a partial send; resend revised files | Med | Med | `src/gateway/router.py`, `src/gateway/session.py` |
| 5 | Back up heartbeat config before upgrades | Low | Low | `src/engine/workspace.py` (heartbeat references; there is no `src/engine/heartbeat.py`) |

## My picks to spike next
- **#1** — smallest change, biggest safety gain.
- **#2** — largest payoff for long-running agent sessions.

## Caveats
Stable 2026.12.21 notes were not itemized; re-check once docs.openclaw.ai is allowed in the session's network settings.
