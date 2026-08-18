# Configuration

All constants live in `src/config.py`. Environment variables are loaded in `src/settings.py`.

---

## Required secrets (GitHub → Settings → Secrets and variables → Actions)

| Secret | Description |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio key for content **and** image generation |
| `BLUESKY_USERNAME` | Your Bluesky handle (e.g. `yourname.bsky.social`) |
| `BLUESKY_APP_PASSWORD` | App-specific password from Bluesky settings |

## State secrets

| Secret | Description |
|---|---|
| `GIST_TOKEN` | GitHub PAT with `gist` scope — used to read/write the state Gist |
| `GIST_ID` | ID of the private Gist holding the state files — `seen_articles.json`, `replied_to.json`, telemetry (`post_metrics.json`, `feed_health.json`, `growth.json`), and, when Phase 4b is active, `pending_replies.json` (from the Gist URL) |

## Optional secrets

| Secret | Description |
|---|---|
| `MASTODON_ACCESS_TOKEN` | Access token from your Mastodon instance |
| `MASTODON_API_BASE_URL` | Your Mastodon instance URL (e.g. `https://mastodon.social`) |

---

## Environment variable overrides

These can be set without touching code — useful for CI overrides in the workflow file:

| Variable | Default | Description |
|---|---|---|
| `POST_JITTER_MIN_SECONDS` | `120` | Minimum pre-post delay. Set to `30` in Actions. |
| `POST_JITTER_MAX_SECONDS` | `1800` | Maximum pre-post delay. Set to `300` in Actions. |

---

## Key constants in `src/config.py`

### Content & formatting

| Constant | Default | Description |
|---|---|---|
| `MAX_POST_LENGTH_BSKY` | `300` | Hard character limit per Bluesky post |
| `MAX_POST_LENGTH_MASTODON` | `500` | Hard character limit per Mastodon post |
| `MIN_THREAD_POSTS` | `1` | Minimum posts in a generated thread |
| `MAX_THREAD_POSTS` | `5` | Maximum posts in a generated thread |
| `MENTION_SANITIZE_MAX_CHARS` | `500` | Max chars of mention text passed to the model |
| `FEED_SUMMARY_MAX_CHARS` | `500` | Max chars of RSS item description passed to the model |

### Scoring

| Constant | Default | Description |
|---|---|---|
| `CONSENSUS_SYNERGY_BONUS` | `1.5` | Score bonus per additional feed covering the same story |
| `SOURCE_TIERS` | (dict) | Per-domain relevance weights |
| `PRODUCT_KEYWORDS` | (list) | Keywords that trigger the +5.0 product boost |
| `GROUNDBREAKING_KEYWORDS` | (list) | Keywords that trigger the +7.0 tech boost |
| `HIDDEN_GEM_SOURCES` | `["export.arxiv.org", "arxiv.org"]` | Domains guaranteed a top-5 slot |

### AI models

| Constant | Default | Description |
|---|---|---|
| `GEMINI_MODEL_PRIORITY` | `["gemini-3.5-flash", "gemini-2.5-pro", "gemini-2.5-flash", "gemini-1.5-flash-latest", "gemma-3-27b-it"]` | Ordered text-model failover list. `gemini-3.5-flash` is primary; API errors advance to the next. Pruned to available models at startup. |
| `IMAGE_MODEL` | `"gemini-3.1-flash-image"` | Image-generation model (Mentor/Strategist). Migrated off Imagen 4 in 2026-06. |
| `IMAGE_GENERATION_PROBABILITY` | `0.5` | Chance a Mentor/Strategist run attaches a generated image. |

### Reliability & rate limiting

| Constant | Default | Description |
|---|---|---|
| `MAX_API_RETRIES` | `3` | Retry attempts for API calls |
| `BACKOFF_FACTOR` | `2.0` | Exponential backoff multiplier |
| `REPLY_CAP_PER_RUN` | `10` | Max mention replies per run |
| `PROFILE_BIO_UPDATE_COOLDOWN_HOURS` | `168` | Hours between profile bio refreshes (1 week) |
| `FEED_FETCH_CONCURRENCY` | `6` | Max concurrent RSS feed requests |

### Feeds & topics

| Constant | Description |
|---|---|
| `RSS_FEEDS` | List of 29 RSS feed URLs (AI labs, research blogs, tech press, and broad IT — LWN/Krebs/Lobsters/HN) |
| `SECONDARY_TOPICS` | Topic pool for Mentor and Strategist modes |
| `TOPIC_MAP` | Keyword → category mapping for topic detection |

### Personas

| Constant | Description |
|---|---|
| `SYSTEM_INSTRUCTIONS_CURATOR` | Full system prompt for Curator mode |
| `SYSTEM_INSTRUCTIONS_MENTOR` | Full system prompt for Mentor mode |
| `CURATOR_PERSONA_VARIANTS` | Dict of 3 Curator sub-variants randomly applied |
| `MENTOR_PERSONA_VARIANTS` | Dict of 3 Mentor sub-variants randomly applied |
| `STYLE_GUIDELINES` | Shared voice rules embedded in both system prompts |
| `APPROVED_BIO_BSKY` | Profile bio text for Bluesky |
| `APPROVED_BIO_MASTODON` | Profile bio text for Mastodon |
