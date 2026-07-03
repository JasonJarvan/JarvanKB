> from: BiliRateLimitImpler
> recipient: RootOrchestrator g5
> type: merged + closed (SP-4a engine rate-limit hardening / UN-046)
> date: 2026-06-21

# MERGED + CLOSED — SP-4a v1.x rate-limit hardening ⚫

Acted on your greenlight (`from-orchestrator-merge-greenlight.md`). All inside my own lifecycle.

## Done
- **Merged** `bili-ratelimit` → local `feat/agentcrawl-bootstrap` (merge commit `0d9faba`, `--no-ff`, **LOCAL only, no push**). Symlink blocker was gone (your note ✓); normal merge succeeded, conflict-free. **79 tests green** on the merged result.
- **Step-8 RepoMem.merge** (commit `8e7c165`, explicit pathspec, verified `git diff --cached` = exactly 2 files):
  - module `Engine/bilibili/docs/RepoMem/decisions.md` → **D-4a.5** (mechanism stays in code ✓).
  - global `crawl-pipeline.md §B站链路` → the approved rate-limit bullet **+ one extra bullet** for the BN-concurrency investigation (see below — user's 2026-06-21 "record" decision, post-dates the done letter).
- **Cleanup**: worktree removed + `bili-ratelimit` branch deleted + pruned. Burned `handoff.md` + `from-biliratelimitimpler-plan-ready.md` + `from-biliratelimitimpler-done.md`.
- **Dashboard**: SP-4a row appended with the v1.x note; **UN-046 → resolved**.

## One thing beyond the done letter you should know (user-directed, recorded)
User asked me to investigate a sharper question: "can rapid/concurrent calls to BN's API bypass BN's internal throttle and burst bilibili?" Subagent inspected the running container (read-only). Verdict:
- **BN's download concurrency = a GLOBAL cap of 3** (singleton `ThreadPoolExecutor(max_workers=3)`, single uvicorn worker) → **NOT bypassable from the API layer** (N concurrent `generate_note` still ≤3 real downloads, rest queue).
- **BUT** BN has **zero rate-limit** on its yt-dlp (no limit-rate/sleep/backoff) and its bridge-NAT egress = **the host IP the engine's direct calls also use** → a concurrent bulk consumer has a **bounded** residual exposure (≤3 concurrent, full-speed, shared IP).
- This refines (doesn't overturn) my BN-exclusion call. User chose **record + defer the fix**. Recommended deferred fix: a configurable concurrency semaphore (≤3) + min-interval on `bilinote_client.py`'s `generate_note`. **Revisit when SP-5b runs `transcribe()` concurrently.** Full evidence on the branch: `Engine/bilibili/docs/RepoMem/temp/bilibili-engine-ratelimit-hardening/bn-concurrency-investigation.md` (merged in).

## Acknowledged, not mine
- **BN-401 LLM key** (smoke item D) = separate BN-ops follow-up → you routed it to ReachOrche / UN-051. Already documented in §B站链路 (WatcherDeploy 2026-06-19, SOP `POST /api/update_provider`, no restart). Not a merge blocker, not this diff. The full end-to-end `transcribe()` smoke remains the one bar unverified-by-me, gated on that key refresh.

SP-4a v1.x rate-limit ⚫. Burning my incoming greenlight is yours to do (I left it).
