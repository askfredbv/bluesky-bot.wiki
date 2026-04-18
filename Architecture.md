# Architecture

## Pipeline overview

Each run follows a linear async pipeline through five stages:

```
cron-job.org (09:00 / 15:30 UTC)
  → GitHub Actions workflow_dispatch
    → mode_selection_stage        — picks Curator or Mentor based on UTC hour
    → content_prep_stage          — fetches RSS feeds, scores items, logs into Bluesky
    → broadcasting_stage          — generates thread via Gemini, posts to both platforms
    → post_run_automation_stage   — handles mentions
    → persistence_stage           — saves seen links and topic memory to state (Gist)
```

Each stage is a standalone async function that receives an immutable dataclass payload and returns a new one. This makes each stage independently testable and easy to reason about under failure.

---

## Stage details

### 1. `mode_selection_stage`
Reads the current UTC hour. Before 11:00 → Curator. After 11:00 → Mentor. Returns `ModeSelectionPayload`.

### 2. `content_prep_stage`
- Loads seen article links and recent topics from state files
- If Curator: fetches all RSS feeds concurrently, scores and ranks items, scrapes OpenGraph metadata for the top item (rich link preview)
- If fewer than 3 high-signal items are found, switches mode to Strategist
- Logs into Bluesky via `load_or_login` (session string cached in Gist; falls back to password login if stale) and fetches the 10 most recent posts (used for style memory)

### 3. `broadcasting_stage`
- At startup, `GEMINI_MODEL_PRIORITY` is pruned to models the Gemini API actually reports as available (`filter_available_models`); non-fatal — if discovery fails, the configured list is used unchanged
- Calls `generate_content()` — builds the prompt, calls Gemini, validates and repairs output
- Applies a randomised pre-post delay (30–300s in CI) to humanise timing
- Reuses the preflight Bluesky client; if preflight failed, attempts one fallback login. If both fail, Bluesky is skipped for that run (logged as `bluesky_broadcast_skipped`) — Mastodon still posts
- Posts to Bluesky and Mastodon concurrently via `asyncio.gather`

### 4. `post_run_automation_stage`
- Checks for Bluesky mentions and generates AI replies (capped at 10 per run)

### 5. `persistence_stage`
- Appends seen article links (capped at 200) to state
- Records the detected topic category for the diversity penalty in future runs

---

## File structure

```
.
├── main.py                    # Async orchestrator & pipeline stages
├── src/
│   ├── agents.py              # Content generation and mention handling
│   ├── bluesky_session.py     # Session string caching via Gist (skip full login on warm runs)
│   ├── broadcasters.py        # Bluesky and Mastodon posting
│   ├── config.py              # Constants, personas, feeds, scoring config
│   ├── facets.py              # Bluesky rich-text facets (clickable URLs + hashtags)
│   ├── file_lock.py           # Cross-platform file locking (fcntl / msvcrt)
│   ├── logger.py              # SafeLogger — strips credentials from output
│   ├── settings.py            # Environment variable loading and validation
│   └── utils.py               # RSS fetching, scoring, metadata scraping, state I/O
├── tests/                     # pytest suite (118 tests)
├── .github/
│   ├── workflows/daily_post.yml      # workflow_dispatch target; triggered by cron-job.org
│   ├── workflows/tests.yml           # Test suite with coverage gate (70%)
│   ├── workflows/schedule-health.yml # Read-only daily monitor for missed external dispatches
│   ├── workflows/lockfile-check.yml  # Fails if requirements.txt is stale
│   ├── workflows/codeql.yml          # Weekly CodeQL security + quality scan (Python)
│   └── dependabot.yml                # Dependency vulnerability scanning
├── requirements.in            # Human-edited dependency constraints
└── requirements.txt           # Fully resolved lockfile (pip-tools)
```

---

## State files

| File | Contents | Max size |
|---|---|---|
| `seen_articles.json` | List of posted article links + recent topic categories | 200 links, 5 topics |
| `replied_to.json` | URIs of Bluesky mentions already replied to | Unbounded |
| `bluesky_session.json` | Cached Bluesky session string (avoids credential login on warm runs) | — |
| `runtime_state.json` | Profile bio update timestamps per platform | — |

**Primary storage: private GitHub Gist** — `seen_articles.json` and `replied_to.json` are read from and written to a private Gist on every run (configured via `GIST_ID` + `GIST_TOKEN` secrets). This means state persists correctly across runs without being committed to the repo.

**Fallback chain**: if `GIST_ID` is not set, the bot falls back to `STATE_STORE_URL` (custom REST endpoint), then to local files on disk. Local files use atomic writes (temp file → `os.replace`) with `.bak` backup and timestamped `.corrupt.*` preservation on decode failure.
