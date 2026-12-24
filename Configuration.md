# Configuration

All constants live in `src/config.py`. Environment variables are loaded in `src/settings.py`.

---

All secrets go in the `production` environment (GitHub → Settings → Environments → production), **not** as repository secrets: that environment deploys from `main` only, while a repository secret is readable from any branch (#287).

## Required secrets

| Secret | Description |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio key. Images always (Anthropic cannot generate them). Text only when the chain falls through to Gemini, or for everything if `ANTHROPIC_API_KEY` is unset |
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
| `ANTHROPIC_API_KEY` | Arms the Anthropic rung (`ANTHROPIC_MODELS`). **Load-bearing since 2026-10-12**, because `ANTHROPIC_CHAIN_POSITION` is `"primary"` and Anthropic now writes the posts and the mention replies. Unset or revoked is still never a failed run: the chain silently becomes Gemini-only and keeps posting in the old voice, which means a dead key is invisible except in the `model_used` log line. Use a key **scoped to a workspace**, never an organisation admin key: the bot needs permission to generate text and nothing else. |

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
| `MASTODON_TAG_ECONOMY_MODELS` | haiku + the three flash models | The models tagging prefers, in chain order. The model chain is ordered by who should WRITE A POST, which is not the question "who should name two hashtags": without this, promoting Sonnet to primary put the dearest model on the cheapest task. A model not on this list is simply not preferred, so forgetting to add one costs money rather than correctness (v4.30.0) |
| `MENTION_SANITIZE_MAX_CHARS` | `500` | Max chars of mention text passed to the model. Parked since 2026-11-16: the daily run no longer answers mentions ([#273](https://github.com/askfredbv/bluesky-bot/pull/273)), so this only matters if the reply path comes back. |
| `FEED_SUMMARY_MAX_CHARS` | `2000` | Max chars of an RSS item's description or content passed to the writer and the grounding check ([#311](https://github.com/askfredbv/bluesky-bot/pull/311), [#338](https://github.com/askfredbv/bluesky-bot/pull/338)) |
| `FEED_SUMMARY_SCORING_CHARS` | `500` | Chars of the summary the scoring reads; scoring is unchanged by the larger cap above |
| `FEED_CONTENT_MIN_GAIN_CHARS` | `200` | A feed's `content:encoded` replaces the summary for the writer and checker only when it adds at least this many characters |
| `FEED_CONTENT_SUMMARY_LEAD_CHARS` | `500` | Chars of the summary kept as the lead when the content text is used |
| `FEED_BACKOFF_AFTER_FAILURES` | `3` | A feed that fails this many fetches in a row, over at least `FEED_BACKOFF_MIN_SPAN_DAYS`, is left alone ([#344](https://github.com/askfredbv/bluesky-bot/pull/344)) |
| `FEED_BACKOFF_MIN_SPAN_DAYS` | `2.0` | The failures must span this many days, so three fetches in one bad day do not count |
| `FEED_BACKOFF_BASE_DAYS` | `2` | Days a feed is left alone after the third failure; it doubles with each further failure, counted from its last fetch |
| `FEED_BACKOFF_MAX_DAYS` | `7` | Cap on the wait |
| `FEED_BACKOFF_SLACK_HOURS` | `1.0` | Room given to both day checks, since runs land on whole days give or take seconds (#351) |
| `GENERATED_IMAGE_ALT_TEXT` | `AI-generated illustration` | Alt text on a post's generated image, on both platforms ([#312](https://github.com/askfredbv/bluesky-bot/pull/312)) |
| `PIONEER_COPY_POST_SHARE` | `0.43` | A Pioneer post is rejected when this share of it is word runs found in the entry's detail ([#319](https://github.com/askfredbv/bluesky-bot/pull/319), [#337](https://github.com/askfredbv/bluesky-bot/pull/337), [#345](https://github.com/askfredbv/bluesky-bot/pull/345)). The line is narrow: copies sit at 44% and up, posts that add something at 42% and below |
| `PIONEER_COPY_MIN_WORDS` | `4` | Length of the word run the copy guard counts |
| `CURATOR_GROUNDING_TIMEOUT_SECONDS` | `30.0` | Budget for one reviewer call in the grounding check, where a second model reads a news-based post against the title and summary the writer saw. A reviewer that runs out of time is skipped for the next; with none left the check counts as failed and the draft is written again ([#248](https://github.com/askfredbv/bluesky-bot/pull/248)) |

### Scoring

| Constant | Default | Description |
|---|---|---|
| `CONSENSUS_SYNERGY_BONUS` | `1.5` | Score bonus per additional feed covering the same story |
| `SOURCE_TIERS` | (dict) | Per-host relevance weights. Matched on the link's hostname, exact or `.suffix`; most specific entry wins; unlisted hosts get 3.0 |
| `PRODUCT_KEYWORDS` | (list) | Keywords that trigger the +5.0 product boost. Matched as whole words with an optional `s/es/d/ed/ing` suffix, not as substrings |
| `MOMENTUM_PRODUCTS` / `MOMENTUM_PRODUCT_BONUS` | (list) / `4.0` | Flagship model names worth a scoring bonus; edited by hand (the manual refresh workflow was removed in v4.37.0). Substring-matched deliberately (entries are version-qualified names); a test forbids bare words |
| `GROUNDBREAKING_KEYWORDS` | (list) | Keywords that trigger the +7.0 tech boost. Whole-word matched, as above |
| `HIDDEN_GEM_SOURCES` | `["export.arxiv.org", "arxiv.org", "thegradient.pub", "bair.berkeley.edu", "ai.stanford.edu", "vkrakovna.wordpress.com"]` | Research sources. Host-matched like `SOURCE_TIERS` |
| `TIME_DECAY_PER_HOUR` | `0.25` | Score lost per hour of age (was `0.5` until 2026-10-06) |
| `TIME_DECAY_MAX` | `12.0` | Cap on total decay, so age cannot outweigh the tier spread |
| `TIME_DECAY_MIN_AGE_HOURS` | `0.0` | Age floor. A future-dated feed item is treated as brand new, never as better than new — an unclamped negative age used to *award* points |
| `TOPIC_REPEAT_PENALTY` | `6.0` | Cooldown charged when a topic was posted on the previous run. Deliberately below the 7-point tier spread (replaced a flat `-12.0`) |
| `TOPIC_REPEAT_DECAY` | `0.55` | Multiplier per run of additional distance, so an older repeat costs less |
| `RECENT_TOPICS_WINDOW` | `5` | How many posted topics are remembered. `General` is recorded like any other category |
| `TIER1_SOURCE_SCORE` | `10.0` | The `SOURCE_TIERS` score that counts as a primary source (an AI lab's own blog) |
| `MIN_GEM_CANDIDATES` | `1` | Research items guaranteed a shortlist slot |
| `MAX_GEM_CANDIDATES` | `2` | Research items allowed, so a preprint batch cannot take every slot. Limits representation, not list length |
| `MIN_TIER1_CANDIDATES` | `2` | Primary sources the shortlist aims for, best-effort — never fabricated, never promoted at a negative score |

### AI models

| Constant | Default | Description |
|---|---|---|
| `GEMINI_MODEL_PRIORITY` | `["gemini-3.8-flash", "gemini-3.6-flash"]` | Ordered text-model failover list. These are the ids Google already routed the 3.7 and 3.5 names to (#380, neither has had a voice trial). The whole list sits below Claude while `ANTHROPIC_CHAIN_POSITION` is `"primary"`; API errors advance to the next. Pruned to available models at startup. |
| `ANTHROPIC_MODELS` | `["claude-sonnet-5-5", "claude-haiku-5-5"]` | The Anthropic rung, in its own preference order, spliced into the chain only when `ANTHROPIC_API_KEY` is set. Spliced *after* `filter_available_models`, never passed into it: that call asks Gemini which models it serves, so a `claude-*` entry would be pruned and the rung would silently vanish at startup. Text only — Anthropic generates no images, so the visual stays Gemini's job whichever model writes. Thinking is pinned off **per model**, not per provider: Haiku takes `{"type": "disabled"}`, Sonnet rejects that with a 400 and takes `{"type": "between_tools"}` (see `thinking_off_for` in `src/llm.py`). |
| `ANTHROPIC_CHAIN_POSITION` | `"primary"` | Whether `ANTHROPIC_MODELS` sits **above** the Gemini chain (`"primary"`) or **below** it (`"fallback"`). Anything unrecognised is treated as `"fallback"` on purpose, so a typo leaves the long-proven Gemini path in charge rather than handing over the feed. **`"primary"` since 2026-10-12, kept 2026-10-26** ([#228](https://github.com/askfredbv/bluesky-bot/pull/228)), on craft grounds rather than metrics. Setting it back to `"fallback"` is the entire revert. |
| `IMAGE_MODEL` | `"gemini-3.1-flash-image"` | Image-generation model. Migrated off Imagen 4 in 2026-06. |
| `IMAGE_GENERATION_PROBABILITY` | `0.85` | Chance of a *generated* image. Applies to the Mentor/Strategist post image and to the Curator fallback card image used when an article has no usable OG thumbnail; it never strips an article's own thumbnail. |

### Reliability & rate limiting

| Constant | Default | Description |
|---|---|---|
| `MAX_API_RETRIES` | `3` | Retry budget for transient errors, shared across the posts of one thread |
| `BACKOFF_FACTOR` | `2.0` | Exponential backoff multiplier for transient errors |
| `RATE_LIMIT_MAX_RETRIES` | `3` | Separate retry budget for rate-limit (429) errors |
| `RATE_LIMIT_BASE_WAIT_SECONDS` | `60` | Wait on a 429 without a `Retry-After` / `X-RateLimit-Reset` header, multiplied by the attempt number |
| `REPLY_CAP_PER_RUN` | `10` | Max mention replies per run. Parked since 2026-11-16: the daily run no longer answers mentions ([#273](https://github.com/askfredbv/bluesky-bot/pull/273)), so this only matters if the reply path comes back. |
| `MENTION_MAX_AGE_HOURS` | `48` | Mentions older than this are never answered, read or not. Replaced the `is_read` filter, which flipped whenever the app was opened ([#236](https://github.com/askfredbv/bluesky-bot/pull/236)). Parked since 2026-11-16: the daily run no longer answers mentions ([#273](https://github.com/askfredbv/bluesky-bot/pull/273)), so this only matters if the reply path comes back. |
| `FEED_FETCH_CONCURRENCY` | `6` | Max concurrent RSS feed requests |

### Feeds & topics

| Constant | Description |
|---|---|
| `RSS_FEEDS` | List of 27 RSS feed URLs (AI labs and vendor blogs, research blogs, tech press, and broad IT — LWN/Krebs/Lobsters/HN) |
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
| `APPROVED_BIO` | The approved bio, one text for Bluesky and Mastodon (it fits Bluesky's 256-char cap). No post times: they shift with DST. Reference text only: pasted manually into each profile UI, and used as the GitHub repo description |
