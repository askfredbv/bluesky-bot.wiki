# Architecture

## Pipeline overview

Each run follows a linear async pipeline through a sequence of stages:

```
cron-job.org (09:00 / 19:00 Brussels: 07:00 / 17:00 UTC summer, 08:00 / 18:00 winter)
  → GitHub Actions workflow_dispatch
    → mode_selection_stage             — Curator before 11:00 UTC; otherwise Mentor or Strategist by date parity
    → content_prep_stage               — fetches RSS feeds, scores items, logs into Bluesky
    → broadcasting_stage               — generates the post via the model chain (Claude, then Gemini), posts to both platforms
    → persistence_stage                — saves seen links and topic memory to state (Gist)
    → capture_post_metrics_stage       — records per-post engagement + formatting features
    → capture_follower_snapshot_stage  — snapshots follower counts (growth telemetry)
```

Each stage is a standalone async function that receives an immutable dataclass payload and returns a new one. This makes each stage independently testable and easy to reason about under failure.

Persistence runs straight after the broadcast (since #128, 2026-09-09). The stages after it are best-effort network calls: if one hangs or the run is cancelled, the record of what was just posted is already saved.

---

## Stage details

### 1. `mode_selection_stage`
Reads the current UTC hour. Before 11:00 → Curator. From 11:00 → Mentor or Strategist, by the parity of the date. Returns `ModeSelectionPayload`.

### 2. `content_prep_stage`
- Loads seen article links and recent topics from state files
- If Curator: fetches all RSS feeds concurrently, scores and ranks items, builds the 5-item shortlist with `select_candidates` (source-mixed, **not** simply the top 5 — see [Scoring](Scoring#candidate-selection)), then scrapes OpenGraph metadata for the top item (rich link preview). If the model goes on to write about a different item, `broadcasting_stage` refetches metadata for that one instead
- If fewer than 3 high-signal items are found, switches mode to Strategist
- Logs into Bluesky via `load_or_login` (session string cached in Gist; falls back to password login if stale) and fetches the 10 most recent posts (used for style memory)

### 3. `broadcasting_stage`
- At startup, `GEMINI_MODEL_PRIORITY` is pruned to models the Gemini API actually reports as available (`filter_available_models`); non-fatal — if discovery fails, the configured list is used unchanged
- The chain is no longer Gemini-only. When `ANTHROPIC_API_KEY` is set, `compose_model_chain` (`src/llm.py`) splices `ANTHROPIC_MODELS` **above or below** the pruned Gemini list depending on `ANTHROPIC_CHAIN_POSITION`, and logs `fallback_provider_armed`. Since 2026-10-12 the position is `"primary"`, so Anthropic writes and Gemini is the fallback. The splice happens *after* `filter_available_models` and the Anthropic entries are never passed into it — that call asks Gemini what it serves, so a `claude-*` entry would be absent from the answer and silently pruned, and the rung would vanish at startup unnoticed
- The image path does **not** go through the chain. `generate_post_image` takes the Gemini key directly and uses `GEMINI_MODEL_PRIORITY[0]` for the visual prompt and `IMAGE_MODEL` to render, so visuals stay Gemini's regardless of who writes the text
- Calls `generate_content()` — builds the prompt, then walks the chain. `_sync_generate` dispatches on the model name: `claude-*` goes to `src/llm.py`, everything else to Gemini. Output from either provider passes through the same JSON parse, `_validate_thread_shape`, `validate_summary` and `_apply_voice_trim`; nothing bypasses them, and an exhausted chain returns empty so the run skips the broadcast rather than shipping something unvalidated
- The Curator may write about a candidate other than the top-ranked one; the link card is built for the item it actually chose
- Applies a randomised pre-post delay (30–300s in CI) to humanise timing
- Reuses the preflight Bluesky client; if preflight failed, attempts one fallback login. If both fail, Bluesky is skipped for that run (logged as `bluesky_broadcast_skipped`) — Mastodon still posts
- Posts to Bluesky and Mastodon concurrently via `asyncio.gather`
- Each post in a thread is retried on its own. Rate-limit and transient errors have separate retry budgets, shared across the thread; when one runs out the thread stops, and the parts already posted stay up (`bluesky_partial_delivery` / `mastodon_partial_delivery`). Nothing already posted is sent again.
- Each Mastodon part carries an idempotency key, so a timeout retry cannot double-post
- The Mastodon copy gets three platform mechanics, in this order: the source link on Curator posts when the text lacks it, "1/2", "2/2" on thread parts, and 1–2 discovery hashtags on the root post. The Bluesky copy is untouched.

### 4. `persistence_stage`
- Appends the posted article's link (canonicalised, capped at 200) to state
- Records the detected topic category for the diversity penalty in future runs (last 5)
- Writes only if at least one platform delivered; a run that reached nobody logs `persistence_skipped_no_delivery` and leaves state untouched

### 5. `capture_post_metrics_stage` and `capture_follower_snapshot_stage`
- Refresh per-post engagement in `post_metrics.json` and snapshot follower counts in `growth.json`
- Best-effort network stages that write their own telemetry files; the post and the seen state are already saved by the time they run

### 6. Mention replies (removed stage)
**Switched off on 2026-11-16 (#273):** the daily run no longer calls `handle_interactions`, so people who react hear from Frederik, not from a model. The function is parked, not deleted. When it ran, it:

- Checks for Bluesky mentions and generates AI replies (capped at 10 per run)
- Picks mentions by age, not by "unread": anything from the last 48 hours (`MENTION_MAX_AGE_HOURS`) that is not in `replied_to` yet. Opening the Bluesky app marks a mention read, which used to hide it from the bot. Answered mentions are dropped before the cap, so they cannot crowd out new ones
- About one mention in five is deliberately left unanswered (`MENTION_NO_REPLY_PROB = 0.2`, logged as `mention_reply_skipped`) so the cadence feels human; it is recorded as handled and never retried
- Walks the same active model chain as the posts, so Sonnet writes the reply and the Gemini rungs are the fallback. If every model fails (`mention_reply_chain_exhausted`), the mention is not recorded and the next run tries again
- A mention inside someone else's thread is answered in that thread (the reply keeps the thread's root); only a fresh mention becomes its own root
- Records each reply in `replied_to` as it lands, so a failure mid-loop cannot lead to answering someone twice
- Skips the whole mention pass if `replied_to` could not be read (`interactions_skipped_untrusted_state`)

---

## File structure

```
.
├── main.py                    # Async orchestrator & pipeline stages
├── src/
│   ├── agents.py              # Content generation, image prompts, mention handling
│   ├── bluesky_session.py     # Session string caching via Gist (skip full login on warm runs)
│   ├── broadcasters.py        # Bluesky + Mastodon posting, per-post retry, Mastodon-only mechanics
│   ├── config.py              # Constants, personas, feeds, prompts (Pioneer corpus → data/pioneers.json)
│   ├── facets.py              # Bluesky rich-text facets (clickable URLs + hashtags)
│   ├── file_lock.py           # Cross-platform file locking (fcntl / msvcrt)
│   ├── llm.py                 # Anthropic text generation (Claude writes the posts since 2026-10-12); text only
│   ├── logger.py              # SafeLogger — strips credentials from output
│   ├── metrics.py             # Telemetry: post_metrics / feed_health / growth
│   ├── net_safety.py          # SSRF-guarded fetching: public-IP allowlist, DNS pinning, safe redirects, size cap
│   ├── news.py                # RSS fetch, relevance scoring, cross-publisher consensus clustering
│   ├── proactive.py           # Phase 4b proactive replies (dormant; human-gated)
│   ├── retry.py               # Rate-limit vs transient classification + backoff budgets
│   ├── settings.py            # Environment variable loading and validation
│   ├── state_store.py         # State I/O: Gist / remote store / local atomic writes (seen, replied-to)
│   └── utils.py               # OG-metadata scrape, the shared image compressor, Pillow bomb cap
├── data/pioneers.json         # Pioneer history corpus (dated anniversaries + undated facts)
├── tests/                     # pytest suite
├── scripts/                   # Helper scripts run by workflows (report_feed_health.py keeps the feed-health
│                              # issue; run_image_audit.py builds the monthly image contact sheet)
├── .github/
│   ├── workflows/daily_post.yml            # workflow_dispatch target (cron-job.org); then the feed-health-issue job
│   ├── workflows/tests.yml                 # Test suite: ruff, mypy, pytest with the 80% coverage gate
│   ├── workflows/workflow-lint.yml         # zizmor over .github/workflows at --min-confidence high (v4.31.0)
│   ├── workflows/image-audit.yml           # Monthly — opens an issue whose body IS the post images (v4.31.0)
│   ├── workflows/schedule-health.yml       # Read-only daily monitor for missed external dispatches
│   ├── workflows/lockfile-check.yml        # Fails if requirements.txt is stale
│   ├── workflows/codeql.yml                # CodeQL security + quality scan (Python)
│   ├── workflows/dependency-audit.yml      # pip-audit on the runtime lockfile: every PR, pushes to main, daily
│   ├── workflows/model-discovery.yml       # Manual diagnostic — lists models the API key can reach
│   ├── workflows/image-probe.yml           # Manual diagnostic — checks the image model returns bytes
│   ├── workflows/mastodon-tag-probe.yml    # Manual diagnostic — re-checks Mastodon tag naming + review
│   ├── workflows/fallback-probe.yml        # Manual diagnostic — --outage {anthropic,gemini}: fails one provider entirely, checks the other still posts
│   ├── workflows/voice-audit.yml           # Manual Gemini voice-critique → GitHub issue
│   ├── workflows/refresh_momentum.yml      # Manual only (since 2026-11-16, #254) — refresh MOMENTUM_PRODUCTS from the news cycle, opens a PR
│   ├── workflows/proactive_scan.yml        # Phase 4b scan (dormant)
│   ├── workflows/approve_pending_reply.yml # Phase 4b approve/reject (dormant, manual)
│   ├── workflows/dependabot-lockfile.yml   # Regenerates both lockfiles on a Dependabot PR and pushes them back
│   └── dependabot.yml                      # Up to three grouped PRs a week (Mon 07:00 Brussels): pip minor/patch, atproto on its own, GitHub Actions minor/patch; plus security updates
├── pyproject.toml             # Dependency constraints (runtime / dev split) + tooling config
└── requirements*.txt          # Fully resolved lockfiles (pip-tools)
```

---

## State files

| File | Contents | Max size |
|---|---|---|
| `seen_articles.json` | List of posted article links + recent topic categories | 200 links, 5 topics |
| `replied_to.json` | URIs of Bluesky mentions already replied to | Unbounded |
| `post_metrics.json` | Per-post engagement + formatting features (Phase 1 telemetry), refreshed ~daily | 30-day window |
| `feed_health.json` | Per-feed fetch outcomes (rolling window) | ~2 weeks of attempts |
| `growth.json` | Follower-count snapshots — the Option 1 success metric | — |
| `pending_replies.json` | Phase 4b staged/approved/rejected reply drafts (only when 4b is active) | — |
| `bluesky_session.json` | Cached Bluesky session string (avoids credential login on warm runs) | — |

**Primary storage: private GitHub Gist** — `seen_articles.json` and `replied_to.json` are read from and written to a private Gist on every run (configured via `GIST_ID` + `GIST_TOKEN` secrets). This means state persists correctly across runs without being committed to the repo.

**A failed read is not an empty read.** If the Gist cannot be read, the bot does not treat that as "no state yet": the update is skipped and logged at ERROR (`seen_articles_update_skipped`, `replied_to_update_skipped`) instead of overwriting real state with an empty list.

**Fallback chain**: if `GIST_ID` is not set, the bot falls back to `STATE_STORE_URL` (custom REST endpoint), then to local files on disk. Local files use atomic writes (temp file → `os.replace`) with `.bak` backup and timestamped `.corrupt.*` preservation on decode failure.
