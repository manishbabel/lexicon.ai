# OpenClaw Watch: 2026-11-30 Digest

**Covers:** 2026.5.27 → 2026.11.12 (stable) · 2026.5.28-beta.2 → 2026.12.1-beta.2 (beta)  
**Sources:** github.com/openclaw/openclaw/releases (primary)  
**Blocked:** releasebot.io, docs.openclaw.ai — unreachable from cloud session network policy

---

## What shipped

| Version | Date | Type | Headline |
|---|---|---|---|
| 2026.11.12 | 29 Nov 2026 | stable (latest) | 122 commits, 89 PRs across runtime/channels |
| 2026.11.11 | 29 Nov 2026 | stable | 134 commits, 100 PRs |
| 2026.11.10 | 25 Nov 2026 | stable | 8,309 commits; major roll-up |
| 2026.10.34 | 26 Nov 2026 | extended-stable (LTS-eq.) | Gateway-only patch; proactive compaction; GPT-6.2; channel hardening |
| 2026.9.6 | Sep 2026 | stable | macOS rebuild; 178 commits; Android skip noted |
| 2026.12.1-beta.2 | 29 Nov 2026 | beta | Email auth, oversized tool results, early runaway-output stops |
| 2026.12.1-beta.1 | 28 Nov 2026 | beta | Resident launcher, 85%-threshold compaction, shareable templates, WSS session share, lean Gateway, skills categories, Cloudflare Access JWT |

---

## What's notable

### 1. Proactive context compaction (2026.10.34 + 2026.12.1-beta.1)
Compaction now runs *before* predicted overflow, not reactively after the provider already cached tool results mid-window. Beta tightens this further: automatic compaction triggers at **85% of the context window**. This prevents the expensive discard of already-cached tool output and reduces token waste from late-triggered compaction.

### 2. Hot-reload for Gateway-side configuration (2026.11.10-beta.3 → 2026.11.x)
MCP server configuration changes apply without restarting the running Gateway. Combined with package updates that "prepare without stopping" the running Gateway (beta.1), this establishes a hot-reload pattern for plugin/provider changes at runtime.

### 3. Non-blocking child-result delivery (2026.10.34)
Ready sub-agent results are delivered as soon as they complete, without waiting for sibling helpers still in flight. Follow-up messages are accepted after the preceding run completes. This decouples sibling completion from the scheduling critical path.

### 4. Hook body size enforcement (2026.11.10-beta.3)
A 1 MiB limit on hook payloads protects the runtime from oversized hook bodies silently degrading throughput. The companion fix in beta.2 also stops runaway tool arguments earlier, generalizing the idea to tool call validation.

### 5. Channel credential hygiene (2026.10.34)
Channel setup now saves tokens to the secret store rather than plaintext config. Combined with Cloudflare Access JWT verification (beta.1) and email sender allowlist matching (beta.2), this forms a coherent hardening arc across channel authentication.

---

## What we can use in Lexicon

Ranked by value/effort. All file paths verified against `src/`.

### A. Proactive compaction threshold — `src/engine/context/compactor.py` · `src/engine/context/pruner.py`
**Value: HIGH · Effort: LOW**

Lexicon's compactor likely fires reactively (at or over limit). Switching to a **predictive trigger** — measuring tokens-to-limit and compacting at ~85% — prevents the pruner from discarding context the LLM provider already cached. `compactor.py` and `pruner.py` already exist; the change is adding a threshold check and passing current-token-count + window-size in.

Spike: read `compactor.py`, find the trigger condition, replace with `tokens / context_window >= 0.85`.

### B. Hot-reload gateway config — `src/gateway/server.py`
**Value: HIGH · Effort: MEDIUM**

Lexicon's Gateway restarts to pick up new tool/provider changes. The OpenClaw pattern applies changes to running server state without a full restart. In Lexicon this would mean watching config/registry for changes and re-initializing only the affected subsystem (e.g. re-loading `src/engine/tools/registry.py` or `src/engine/llm/router.py`) rather than bouncing the whole server.

Spike: add a `SIGHUP`/file-watch handler in `server.py` that re-loads tool and LLM provider registries in place.

### C. Non-blocking sub-agent queue — `src/engine/queue.py` · `src/engine/runner.py`
**Value: MEDIUM · Effort: MEDIUM**

If Lexicon's runner waits for all delegated work before returning any result, adopting per-result streaming delivery would reduce latency for the common case where one sub-agent finishes early. The pattern is to yield completed work immediately rather than joining all workers.

Spike: check `queue.py` for a `join()`/`gather()` on sub-tasks; replace with an `as_completed` iteration.

### D. Hook payload size limit — `src/engine/hooks/loader.py`
**Value: MEDIUM · Effort: LOW**

No obvious size guard on hook bodies in Lexicon. Adding a configurable cap (default 1 MiB) on hook input size in `loader.py` before dispatch prevents silent slowdowns when a hook receives an unexpectedly large tool result.

Spike: add `if len(payload) > MAX_HOOK_BODY: raise HookBodyTooLargeError` in the loader.

### E. Oversized tool-result truncation — `src/engine/runner.py` · `src/engine/context/pruner.py`
**Value: MEDIUM · Effort: LOW**

Beta.2 notes that oversized tool results now keep their *cut-off ends* (the most recent content) rather than losing them to mid-string truncation. If Lexicon truncates from the tail, flipping to head-truncation on tool results preserves the last (usually most relevant) tokens.

---

## Picks for what to spike next

1. **Proactive compaction threshold (A)** — single-file change, directly reduces token waste and provider cache misses. High-confidence win.
2. **Hook payload cap (D)** — one-liner guard in `loader.py`; pure defensive hardening with no downside.
3. **Hot-reload gateway config (B)** — more involved but has real operational value; worth prototyping in `server.py` behind a flag.
