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
| `MAX_HASHTAGS_PER_POST` | `2` | Hashtag ceiling per post, shared by the generated text and the Mastodon discovery tags |
| `MASTODON_TAGS_ENABLED` | `True` | Kill switch for the Mastodon-only discovery tags |
| `MENTION_SANITIZE_MAX_CHARS` | `500` | Max chars of mention text passed to the model |
| `FEED_SUMMARY_MAX_CHARS` | `500` | Max chars of RSS item description passed to the model |

### Scoring

| Constant | Default | Description |
|---|---|---|
| `CONSENSUS_SYNERGY_BONUS` | `1.5` | Score bonus per additional feed covering the same story |
| `SOURCE_TIERS` | (dict) | Per-domain relevance weights |
| `PRODUCT_KEYWORDS` | (list) | Keywords that trigger the +5.0 product boost |
| `MOMENTUM_PRODUCTS` / `MOMENTUM_PRODUCT_BONUS` | (list) / `4.0` | Flagship model names worth a scoring bonus; refreshed monthly by `refresh_momentum.yml` |
| `GROUNDBREAKING_KEYWORDS` | (list) | Keywords that trigger the +7.0 tech boost |
| `HIDDEN_GEM_SOURCES` | `["export.arxiv.org", "arxiv.org", "thegradient.pub", "bair.berkeley.edu", "ai.stanford.edu", "vkrakovna.wordpress.com"]` | Research sources guaranteed one top-5 slot |

### AI models

| Constant | Default | Description |
|---|---|---|
| `GEMINI_MODEL_PRIORITY` | `["gemini-3.7-flash", "gemini-3.5-flash", "gemini-2.5-pro", "gemini-2.5-flash"]` | Ordered text-model failover list. `gemini-3.7-flash` is primary (kept 2026-08-19 after a live voice trial); API errors advance to the next. Pruned to available models at startup. |
| `IMAGE_MODEL` | `"gemini-3.1-flash-image"` | Image-generation model. Migrated off Imagen 4 in 2026-06. |
| `IMAGE_GENERATION_PROBABILITY` | `0.85` | Chance of a *generated* image. Applies to the Mentor/Strategist post image and to the Curator fallback card image used when an article has no usable OG thumbnail; it never strips an article's own thumbnail. |

### Reliability & rate limiting

| Constant | Default | Description |
|---|---|---|
| `MAX_API_RETRIES` | `3` | Retry budget for transient errors, shared across the posts of one thread |
| `BACKOFF_FACTOR` | `2.0` | Exponential backoff multiplier for transient errors |
| `RATE_LIMIT_MAX_RETRIES` | `3` | Separate retry budget for rate-limit (429) errors |
| `RATE_LIMIT_BASE_WAIT_SECONDS` | `60` | Wait on a 429 without a `Retry-After` / `X-RateLimit-Reset` header, multiplied by the attempt number |
| `REPLY_CAP_PER_RUN` | `10` | Max mention replies per run |
| `FEED_FETCH_CONCURRENCY` | `6` | Max concurrent RSS feed requests |

### Feeds & topics

| Constant | Description |
|---|---|
| `RSS_FEEDS` | List of 33 RSS feed URLs (AI labs and vendor blogs, research blogs, tech press, and broad IT — LWN/Krebs/Lobsters/HN) |
| `SECONDARY_TOPICS` | Topic pool for Mentor and Strategist modes |
| `MENTOR_TOPICS` | Topic pool for the Mentor run |
| `TOPIC_MAP` | Keyword → category mapping for topic detection |

### Personas

| Constant | Description |
|---|---|
| `SYSTEM_INSTRUCTIONS_CURATOR` | Full system prompt for Curator mode |
| `SYSTEM_INSTRUCTIONS_MENTOR` | Full system prompt for Mentor mode |
| `CURATOR_PERSONA_VARIANTS` | Dict of 3 Curator sub-variants randomly applied |
| `MENTOR_PERSONA_VARIANTS` | Dict of 3 Mentor sub-variants randomly applied |
| `STYLE_GUIDELINES` | Shared voice rules embedded in both system prompts |
| `APPROVED_BIO_BSKY` | Approved Bluesky bio. Reference text only: bios are pasted manually into the profile UI |
| `APPROVED_BIO_MASTODON` | Approved Mastodon bio. Reference text only, as above |
