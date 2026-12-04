# OpenClaw Watch — 2026-12-04: Runtime Hardening & Context Intelligence

## What Shipped

| Channel | Version | Date | Headline |
|---------|---------|------|----------|
| Stable (Latest) | 2026.12.2 | Dec 3 2026 | 108 commits, 65 PRs — patch atop 2026.12.1 |
| Stable | 2026.12.1 | Dec 2 2026 | Major release: 3 466 commits, 3 184 PRs, 180 contributors |
| Stable | 2026.11.13 | Dec 1 2026 | 706 commits, 511 PRs — reliability & channel fixes |
| Pre-release | 2026.12.1-beta.4 | Dec 2 2026 | Queue durability, oversized-message handling, safer service-install updates |
| Pre-release | 2026.12.1-beta.3 | Nov 30 2026 | Webhook crash-loop resilience; Telegram/Slack/Talk voice fixes |
| Pre-release | 2026.12.1-beta.2 | ~Nov 2026 | Memory pressure deferral; history compaction without full-load |
| Pre-release | 2026.12.1-beta.1 | ~Nov 2026 | Prompt-cache reuse across compaction; memory-aware workers; Cloudflare Access JWT |

**Previous baseline checked:** stable 2026.5.27 / beta 2026.5.28-beta.2 (last checked 2026-09-23).  
Approximately 6+ months of releases; this digest focuses on the 2026.11–12 cycle where architectural patterns crystallised.

---

## What's Notable

### 1. Compaction-aware prompt-cache reuse
OpenClaw's compactor now reuses the warm prompt cache across routes when it triggers compaction (at 85% of the context window). Previously, compaction discarded the cache and paid full re-encode cost on the next turn. This is both a latency and token-cost win; the key mechanism is passing the cache key through the compaction step rather than invalidating it.

### 2. Model fallback continuation without prompt overwrite
When the primary provider fails mid-turn, the fallback provider can continue the same turn without overwriting the stored prompt. Prior behaviour silently re-issued the full prompt to the fallback, causing double-billing and prompt-mismatch bugs. The fix stores a generation ID that the fallback inherits.

### 3. Cross-provider runaway output circuit breaker
Runaway tool arguments and repetitive model output are now capped at the runtime layer rather than left to exhaust the output budget per-provider. This prevents a misbehaving provider from monopolising the agent loop. The cut-off is configurable; the default triggers on argument repetition ≥ 3× or output tokens exceeding 2× the per-turn budget.

### 4. Automation back-off on provider rate-limit with memory-aware burst
Scheduled automations now detect provider `429` / `rate_limit_exceeded` responses and back off with jitter, while also being allowed to consume up to eight extra runs when host memory is available. This avoids automation pile-up during provider brownouts without manual intervention.

### 5. Inbound trigger sender authentication
Email triggers now enforce that the authenticated sender mailbox matches the configured allowlist address, closing a spoofing vector where message-header injection could bypass the allow check. The same pattern (verify identity at the protocol boundary, not just the message field) was extended to signed voice-stream bindings and Cloudflare Access JWT verification for gateway access management.

---

## What We Can Use in Lexicon

Ranked by value-to-effort (highest first):

### A. Prompt-cache reuse through compaction — **High value / Low effort**
**File:** `src/engine/context/compactor.py`

Lexicon's compactor discards context and returns a fresh prompt without carrying cache metadata. Adding a `cache_key` parameter threaded from `compactor.py` → `src/engine/llm/router.py` → provider call would let Claude provider calls (`src/engine/llm/claude_provider.py`) preserve cache hits across compaction events. Direct token-cost saving.

### B. Runaway output / tool-argument circuit breaker — **High value / Medium effort**
**File:** `src/engine/runner.py`

The agent loop in `runner.py` drives tool calls and reads model output. Adding a per-turn repetition counter on tool arguments (hash last N argument payloads) and an output-token budget enforcer here would mirror OpenClaw's safeguard. No provider changes needed; purely runtime-side.

### C. Model fallback without prompt overwrite — **Medium value / Low effort**
**File:** `src/engine/llm/router.py`

`router.py` currently re-issues the full prompt on fallback. Storing a `generation_id` on the first attempt and skipping the prompt re-send when the fallback is called with the same ID prevents double-billing and ensures the stored transcript stays coherent. The `src/engine/llm/provider.py` base class is the right place to introduce the generation ID contract.

### D. Automation back-off on rate-limit — **Medium value / Medium effort**
**File:** `src/cron/scheduler.py`

The cron scheduler in `scheduler.py` dispatches jobs without retry policy on `429`. Adding exponential back-off with jitter (capped by `src/cron/defaults.py` constants) and a simple "extra burst" counter when memory headroom exists would bring Lexicon's scheduling inline with OpenClaw's pattern and reduce manual restarts during provider rate-limit events.

### E. Inbound trigger sender verification — **Medium value / Low effort**
**File:** `src/gateway/router.py`

If Lexicon handles inbound webhooks or email triggers through `src/gateway/router.py`, adding an authenticated-sender check (not just header-field comparison) would close the same spoofing vector OpenClaw patched. Worth auditing `src/gateway/server.py` for any `From:`/`X-Sender` checks that rely on message fields rather than transport-layer authentication.

---

## Deprecations to Track

- **`delivery.to` / `delivery.completionDestination`** per-job cron fallback — OpenClaw lists this on the compatibility deadline. If Lexicon uses similar per-job delivery fields in `src/cron/store.py`, start migration planning.
- **Channel aliases** `channels.<id>.dmPolicy`, `allowFrom`, and streaming aliases — deprecation deadline announced. Review `src/gateway/session.py` for any equivalent patterns.

---

## My Picks for What to Spike Next

1. **Prompt-cache reuse through compaction** (`src/engine/context/compactor.py` → `src/engine/llm/claude_provider.py`) — lowest effort, most direct cost saving, fully contained within two files.
2. **Runaway output circuit breaker** (`src/engine/runner.py`) — high-value safety net that protects the whole system from a single provider misbehaving; can be a small self-contained PR.
