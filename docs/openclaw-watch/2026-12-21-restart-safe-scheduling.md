# OpenClaw watch — 2026-12-21: restart-safe scheduling, fallback continuity

## What shipped
- **Stable 2026.12.17** (Dec 21) and **2026.12.16** (Dec 19): the release pages show only commit and PR counts. The detailed notes live in `CHANGELOG/2026.12.1x.md` and were not readable from this run, so nothing is claimed about their contents.
- **Beta 2026.12.18-beta.3** (Dec 21):
  - A model that runs out of quota can hand off to a compatible fallback, which continues from the recorded tool results.
  - Overdue one-shot reminders and finished helpers no longer run twice after a Gateway restart.
  - `/think xhigh` works on supported Gemini models.
- **Beta 2026.12.18-beta.2** (Dec 19):
  - Scheduled work resumes after a restart without repeating a completed write.
  - Queued web chat messages no longer get stuck or send twice.
  - Browser snapshots keep sensitive form values out of labels and references.
- **Beta 2026.12.18-beta.1** (Dec 18):
  - Knowledge imports cover saved memories, for all agents or one selected agent.
  - Session creators can approve a guest's tool call once, for the session, or for a role.
  - One-time reminders survive a restart during delivery retries.

Not covered: the baseline in state.json (2026.5.27) is seven months old, and releases between then and now were not reviewed. `docs/openclaw-watch/2026-05-29-baseline.md` is not in this repo, so this digest has no baseline to mirror.

## What's notable
1. **Idempotent scheduled work.** Three separate fixes in three betas target double execution across restarts: one-shot reminders, helpers, and completed writes. This is a recurring failure mode in their scheduler.
2. **Fallback with state handoff.** A quota failure no longer restarts the turn. The fallback model continues from recorded tool results.
3. **Scoped approvals.** Tool approval can be granted once, per session, or per role.
4. **Redaction at the boundary.** Sensitive values are kept out of browser snapshot labels and references.
5. **Dedup of queued inbound messages.** Queued chat messages are no longer sent twice.

## What we can use in Lexicon (value / effort)
| # | Idea | Value | Effort | File |
|---|------|-------|--------|------|
| 1 | Persist an "executed" marker for one-shot and agent jobs, and skip jobs already run on startup. `_execute_job` sets `last_run` in memory at line 191; check that it is saved to the store before the job runs. | High | Low | `src/cron/scheduler.py`, `src/cron/store.py` |
| 2 | Dedup key for queued inbound messages, so a retry or restart doesn't process one twice. | Med | Low | `src/engine/queue.py` |
| 3 | Provider fallback that carries the transcript and tool results over when the primary hits quota. The router only resolves a provider per persona today. | Med | Med | `src/engine/llm/router.py`, `src/engine/runner.py` |
| 4 | Once, session, or role scope for tool approvals, as a hook. | Low | Med | `src/engine/hooks/builtin.py` |
| 5 | Redact sensitive values from tool output before it enters transcripts or memory. | Med | Low | `src/engine/tools/registry.py` |

## My picks to spike next
1. **#1 (scheduler idempotency).** It is small and prevents duplicate agent runs after a deploy.
2. **#2 (queue dedup)**, as a follow-on in the same area.

Note: I did not read the full code paths. Check the actual persistence behavior before treating #1 as a confirmed gap.
