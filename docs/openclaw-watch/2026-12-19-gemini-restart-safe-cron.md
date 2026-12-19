# OpenClaw watch — 2026-12-19

## What shipped
Sources: github.com/openclaw/openclaw/releases (docs.openclaw.ai and releasebot were not reachable from this session; only the first ~100k chars of the releases page were read, so notes below are headlines only).

- **2026.12.16** (stable, 2026-12-19): Gemini Helium / NemoChonk Nano+Flash models across providers; scheduled agents skip auto-retry when a failed run may already have made changes; long chats keep requests and match late tool results after history is shortened; after Gateway restart, finished work is recognized instead of repeated/double-sent; Gemini voice-note transcription with partial transcripts.
- **2026.12.18-beta.2** (beta, 2026-12-19): `google/gemini-helium` with thinking levels minimal–xhigh; scheduled work resumes after restart without repeating a write that already succeeded; browser snapshots keep sensitive form values out of labels/refs; queued web-chat messages no longer stuck or double-sent.
- Baseline was 2026.5.27 / 2026.5.28-beta.2 — many releases in between (2026.12.8, .9, .12 seen) were not reviewed.

## What's notable
1. **Side-effect-aware cron retries** — don't retry a failed scheduled run if it may have mutated state.
2. **Restart-safe completion tracking** — Gateway recognizes finished work after restart; no duplicate sends.
3. **Compaction keeps tool-call pairing** — late tool results still match their requests after history shortening.
4. **Redaction of sensitive form values** in browser snapshots.
5. **Queue de-dup** — queued chat messages never stuck or double-sent.

## What we can use in Lexicon (value/effort)
| # | Idea | Value | Effort | Files (verified) |
|---|------|-------|--------|------------------|
| 1 | Mark cron runs "may have written" and skip auto-retry; persist run completion so restarts don't re-run/re-send | High | Med | `src/cron/scheduler.py`, `src/cron/store.py` |
| 2 | Idempotency/dedup keys on queued messages and outbound sends | High | Low-Med | `src/engine/queue.py`, `src/gateway/router.py` |
| 3 | Ensure compactor/pruner never orphan tool_use/tool_result pairs | Med | Low | `src/engine/context/compactor.py`, `src/engine/context/pruner.py` |
| 4 | Redact sensitive values in tool output / transcripts | Med | Low | `src/engine/tools/web_search.py`, `src/engine/memory/transcript_index.py` |
| 5 | Add Gemini provider | Low | Med | `src/engine/llm/router.py`, `src/engine/llm/provider.py` |

(Note: `src/engine/heartbeat.py` mentioned in the watch brief does not exist in the repo.)

## My picks to spike next
1. Restart-safe cron: record run state in `src/cron/store.py`, skip retry after possible writes in `src/cron/scheduler.py`.
2. Dedup keys in `src/engine/queue.py`.
