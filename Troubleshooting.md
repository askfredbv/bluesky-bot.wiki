# Troubleshooting

---

## 429 rate-limit error (Bluesky or Mastodon)

**Cause**: The platform returned HTTP 429 (Too Many Requests) while posting.

**Behaviour**: Each post in a thread is retried on its own. On a 429 the bot waits for the time in the `Retry-After` header (Bluesky) or `X-RateLimit-Reset` (Mastodon) when one is present, and otherwise `RATE_LIMIT_BASE_WAIT_SECONDS` (60) × the attempt number. Rate-limit errors have their own budget, `RATE_LIMIT_MAX_RETRIES` (3), shared across the thread, and each retry is logged as `rate_limit_hit`. When the budget runs out, `rate_limit_exhausted` is logged, the thread stops, and the parts already posted stay up (`bluesky_partial_delivery` / `mastodon_partial_delivery`). Nothing already posted is sent again.

**Fix**: Usually self-healing — the next scheduled run will succeed once the rate limit window resets.
1. Search the Actions log for `rate_limit_hit` to confirm it was a 429 and see the wait times
2. If `rate_limit_exhausted` appears consistently across multiple runs, you may be hitting a sustained rate limit — check what else posts from the account that day. (Mention replies used to be the usual extra load; they are parked since 2026-11-16, [#273](https://github.com/askfredbv/bluesky-bot/pull/273).)
3. Bluesky's rate limits are per-app-password, not per-account — issuing a new app password resets the counter if needed

---

## Bluesky skipped for a run — Mastodon posted but not Bluesky

**Cause**: Both the preflight login and the fallback login in `broadcasting_stage` timed out or failed (usually a transient `InvokeTimeoutError` from the Bluesky API).

**Fix**: This is typically self-healing — the next scheduled run will retry. To confirm:
1. Open the Actions log for the failed run and search for `bluesky_broadcast_skipped` or `bluesky_broadcast_login_failed`
2. If the error is `InvokeTimeoutError`, Bluesky's API was slow — no action needed
3. If the error is `AuthenticationRequired` or similar, check that `BLUESKY_APP_PASSWORD` is still valid (app passwords can be revoked in Bluesky Settings → App Passwords)

---

## Workflow didn't run at the scheduled time

**Cause**: GitHub's native cron scheduler is delayed (up to ~1 hour under load).

**Fix**: The bot now uses cron-job.org to trigger runs via `workflow_dispatch`. Check the cron-job.org dashboard to confirm the job fired and returned `204`. If it returned `401`, the GitHub token has expired — regenerate it and update the header in cron-job.org.

---

## 401 Unauthorized from cron-job.org

**Cause**: Token expired, incorrect format, or wrong permissions.

**Fix**:
1. Check the `Authorization` header — it must be `Bearer <token>` (no quotes around the token)
2. Regenerate the token at GitHub → Settings → Developer settings → Personal access tokens
3. Ensure the token has **Actions: Read and write** on the `bluesky-bot` repository

---

## `KeyError: 'description'` or similar in agents.py

**Cause**: RSS item dict is missing an expected field.

**Fix**: The `generate_content` function uses `i.get('description', '')` — if you see this error on a custom branch, check that `fetch_single_feed` (in `src/news.py`) is returning `description` (not `summary`) in the item dict.

---

## Post cut off mid-word

**Cause**: Old versions split at a fixed character position (fixed in v4.7.0), and the word-boundary truncator that replaced it still produced posts that stopped mid-sentence.

**Behaviour now**: Nothing truncates a post. Since v4.15.3, `_validate_thread_shape` in `src/agents.py` rejects any post over 300 characters, and generation retries or moves to the next model. A post that stops mid-sentence on a current version is a bug worth reporting with the run log.

Mention replies get the same guarantee a different way: an overlong reply is cut after its last complete sentence within `REPLY_MAX_CHARS` (250), and a reply with no complete sentence that fits is not posted (`mention_reply_skipped_unfit`). Mention replies are parked since 2026-11-16 ([#273](https://github.com/askfredbv/bluesky-bot/pull/273)); the code is kept, not called.

---

## Content sounds generic / corporate

**Cause**: System prompts in `src/config.py` may have been reverted or overwritten.

**Fix**: Verify `STYLE_GUIDELINES` contains the verbatim style reference quotes and that `SYSTEM_INSTRUCTIONS_CURATOR` / `SYSTEM_INSTRUCTIONS_MENTOR` include `{STYLE_GUIDELINES}`.

---

## All models failing — no post at all

**Cause**: every model in the chain failed: both Anthropic models (key revoked, credit used up, outage) and every Gemini model (quota, key, outage).

**Fix**:
1. Check the Anthropic console and Google AI Studio for key, credit and quota status
2. The bot tries `claude-sonnet-5-5 → claude-haiku-5-5 → gemini-3.7-flash → gemini-3.5-flash` before giving up
3. If every model fails, the run logs `model_unavailable` events and skips the run cleanly (no placeholder post) — check GitHub Actions logs for which model failed and why

---

## Mastodon posts not appearing

**Cause**: `MASTODON_ACCESS_TOKEN` or `MASTODON_API_BASE_URL` secret missing or invalid.

**Fix**: Mastodon is optional — if the secret is missing or the post fails, Bluesky still posts. Check the Actions log for `broadcast_task_failed` with `platform: mastodon`. Re-generate the access token in your Mastodon instance settings.

## Curator post on Mastodon has no source link

**Cause**: The bot appends the article link to the Mastodon root post when the text lacks it. If adding it would push the root past 500 characters, it ships without the link and logs `mastodon_source_link_too_long`.

---

## `requirements.txt` out of sync CI failure

**Cause**: A dependency in `pyproject.toml` was changed but the lockfiles were not regenerated.

**Fix**:
```bash
pip install pip-tools
pip-compile --no-header --no-annotate --strip-extras --output-file requirements.txt pyproject.toml
pip-compile --no-header --no-annotate --strip-extras --extra dev --output-file requirements-dev.txt pyproject.toml
```

---

## Test coverage gate failing

**Cause**: New code added to `main.py` or `src/` without corresponding tests, dropping total coverage below 80%.

**Fix**: Add tests for the new paths. The gate is `--cov-fail-under=80` in `.github/workflows/tests.yml`; it measures `main.py` and `src/` together.

---

## Bot re-posting articles it already covered

**Cause**: State is not persisting between runs — `seen_articles.json` is starting empty on every run.

**Fix**:
1. Confirm `GIST_ID` and `GIST_TOKEN` are set as repo secrets
2. Check the Actions log for `gist_state_read_failed` or `gist_state_save_failed` events
3. Common causes: token expired, wrong Gist ID, PAT missing `gist` scope
4. Regenerate the PAT at GitHub → Settings → Developer settings → Fine-grained tokens and ensure the `Gists: Read and write` permission is ticked

---

## A `feed-health` issue was opened

**What it means**: a configured feed in `RSS_FEEDS` looks dead. After every scheduled run, the `feed-health-issue` job in `daily_post.yml` reads `feed_health.json` and keeps one issue, labelled `feed-health`, listing each flagged feed with its signal:
- **broken**: no successful fetch for more than 3 days (the URL, DNS or the server is failing)
- **stale**: it fetches, but has had no usable entry for more than 14 days (a moved feed or a format change). `developers.openai.com` is exempt: it publishes rarely.

The body is rewritten when the facts change, a comment is added only when the set of flagged feeds changes, and the issue closes itself on the first run where nothing is flagged. An unreadable `feed_health.json` changes nothing, so it cannot close a real issue. The run log carries the same finding as `feed_persistently_unhealthy`.

**Fix**: open the feed URL. If it moved, replace it in `RSS_FEEDS` (`src/config.py`); if it is gone, remove it.

---

## The image path

| Event | What it means |
|---|---|
| `image_attached` | A generated image was uploaded and attached. (Bluesky carries it as an image embed; the Curator's fallback card carries it as the link-card thumbnail.) |
| `image_absent` (WARN) | The image branch was entered and produced nothing. Previously invisible, which let a silent regression run for days in 2026-08. Read the `error_msg`. |
| `visual_prompt_craft_failed` (WARN) | The model that writes the image prompt failed, so the fallback prompt was used. Not fatal: the no-text/no-people constraints are appended afterwards either way, so a failed craft step cannot produce a captioned image. |
| `image_too_large` (WARN) | Still over Bluesky's 1 MB blob limit after compression, so the post shipped without the picture rather than failing. |

**If an image comes out with words in it**, that is a real defect and not a model quirk: `VISUAL_PROMPT_CONSTRAINTS` forbids text, letters, numbers, labels, signage and watermarks, and people, hands and faces. Between 2026-04-18 and 2026-10-19 those constraints were given only to the model that *wrote* the prompt and never to the model that *drew*, and nothing in CI could see it. The monthly `image-audit.yml` issue exists so a human looks at the pictures on a cadence — it is the only instrument that catches this class.


## Log events that mean a guard worked

These look alarming and are not failures. Each one means the bot declined to do something harmful:

| Event | What it means |
|---|---|
| `seen_articles_update_skipped` (ERROR) | The Gist read failed, so the bot did not overwrite the seen state with an empty list. Fix the read failure; the state is intact. |
| `replied_to_update_skipped` (ERROR) | The same guard for `replied_to`. |
| `interactions_skipped_untrusted_state` (ERROR) | `replied_to` could not be read, so the mention pass was skipped rather than answering people a second time. |
| `broadcast_reserved` / `broadcast_settled` | The normal pair. The story is claimed in remote state BEFORE the post goes out and settled after, so a run that posts and then dies cannot have the same story re-selected by the next run. Seeing both in a run is what healthy looks like. (v4.31.0) |
| `broadcast_reservation_not_readable` (ERROR) | The claim could not be read back at settlement, so the bot does not know whether its own reservation stands. It declines to act on the guess. The first version of this could not tell "the claim is absent" from "I could not read the state", which would have made the guard repost the very story it exists to protect. (v4.31.0) |
| `broadcast_claim_release_failed` / `broadcast_release_not_readable` (ERROR) | The claim could not be released after a failed broadcast. The story stays reserved, so the next run skips it rather than risking a double post; it returns to the pool when the reservation window lapses. (v4.31.0) |
| `feed_health_save_skipped` / `post_metrics_save_skipped` / `growth_save_skipped` (ERROR) | The telemetry read was untrusted, so this run's rows were not written back. Losing one run of telemetry beats overwriting the stored series with a synthesised or stale snapshot. (v4.30.0) |
| `feed_health_read_untrusted` / `post_metrics_read_untrusted` / `growth_read_untrusted` (ERROR) | The Gist read failed and no fallback tier had state, so the empty default is a guess rather than an observation. Pairs with the skip above. (v4.30.0) |
| `feed_health_gist_malformed` / `post_metrics_gist_malformed` / `growth_gist_malformed` (ERROR) | The Gist read SUCCEEDED but returned a shape nobody can interpret. That is corrupt remote state, not absent state, so it is treated as untrusted rather than written over. (v4.30.0) |
| `pending_replies_schema_invalid` (ERROR) | The same rule for the Phase 4b state file. (v4.30.0) |
| `url_rejected_unsafe_chars` | A feed link still held whitespace, a control character or a Unicode separator after trimming, so the entry was dropped. Those bytes must be percent-encoded in a URL, so the value was two things stuck together: in practice a link with a mention and a hashtag appended after it. (v4.30.0) |
| `mastodon_source_link_rejected` | The same check at the point of publication: the source link was not a single clean http(s) URL, so the post shipped without it rather than carrying whatever else was in the string. The post is never dropped for this. (v4.30.0) |
| `fetch_deadline_exceeded` | A fetch used its whole working-time budget (45s) and was abandoned. The budget counts time spent connecting and reading, not time queued behind another fetch on the resolver lock, so one slow origin cannot expire the batch waiting behind it. (v4.30.0) |
| `momentum_feed_fetch_blocked` / `momentum_feed_http_error` | The `MOMENTUM_PRODUCTS` refresh could not read a feed, or got a non-success status. It now fetches through the same SSRF guard as the daily path; the specific cause is logged by `net_safety` one line earlier. (v4.30.0) |
| `persistence_skipped_no_delivery` | Neither platform received the post, so no topic or Pioneer cooldown was recorded for a post that never ran. |
| `og_image_unusable` | The publisher's thumbnail could not be decoded or was too large, so it was dropped and the Curator's generated fallback image could run. |
| `mastodon_tags_failed` (WARN) | Tagging raised and the post shipped untagged. Tags are decoration and must never cost a post, so this is caught by design — but it is NOT nothing: between 2026-10-12 and 10-14 it fired every run with `Anthropic API key is missing or empty`, because the tag pass was handed the active model chain without the key that reaches it, and every Mastodon post went out with no discovery tags. Read the `error_msg`. (v4.30.0) |
| `curator_grounding_passed` | The grounding check found the post claims only what its source says. Names the `reviewer` model. ([#248](https://github.com/askfredbv/bluesky-bot/pull/248)) |
| `curator_grounding_failed` (WARN) | The post claims more than its source. Read `problems` against the source: the draft is written again, and a run where no draft grounds posts nothing. It also checks Pioneer posts against their entry, and then carries the `entry_id`. The 2026-11-05 to 11-20 readout found every one of 17 rejections right ([#252](https://github.com/askfredbv/bluesky-bot/issues/252)). |
| `feed_backoff_skipped` | A feed that keeps failing is left out of this run; it is retried when its wait ends ([#344](https://github.com/askfredbv/bluesky-bot/pull/344)). Names the `feed` and `consecutive_failures`. A skip for a feed that is not actually down means the span or count is wrong (`FEED_BACKOFF_*`). |
| `feed_entry_skipped_sponsored` | A paid placement was dropped from a feed by its URL: a path segment `sponsored` or starting with `sponsored-`, as The Register files them ([#352](https://github.com/askfredbv/bluesky-bot/pull/352)). Sponsorship marked only in the text is not caught. |
| `feed_backoff_check_failed` (WARN) | The feed history could not be read, so every feed was fetched. A skip we cannot justify is worse than one extra fetch. |
| `curator_grounding_check_failed` (WARN) | No reviewer could give a verdict (`curator_grounding_unavailable` or `curator_grounding_unusable` one line earlier). Treated like a failed check: a broken check is not a pass. |
| `curator_output_reference_rejected` (WARN) | The post named a URL or handle outside the source it chose, so it was refused ([#284](https://github.com/askfredbv/bluesky-bot/pull/284)). |
| `feed_entries_capped` | A feed returned more than 50 eligible entries; only 50 go into consensus clustering. Routine for the arXiv feeds ([#278](https://github.com/askfredbv/bluesky-bot/pull/278)). |
| `mention_reply_model_failed` (WARN) | One model failed to write a mention reply, and the next model in the chain was tried. Read `model` and `error_msg`. ([#236](https://github.com/askfredbv/bluesky-bot/pull/236)) |
| `mention_reply_chain_exhausted` (ERROR) | Every model failed for this mention. It is deliberately not recorded in `replied_to`, so the next run tries it again, as long as it is still within `MENTION_MAX_AGE_HOURS` (48). ([#236](https://github.com/askfredbv/bluesky-bot/pull/236)) |
| `mention_reply_skipped_unfit` | A mention reply was empty or had no complete sentence within 250 characters, so it was not posted rather than going out cut mid-word. |

---

## Log events for reading a Curator run

Not failures. These are how you find out *why* a run picked what it picked — start here when the feed looks wrong rather than broken.

| Event | What it means |
|---|---|
| `curator_candidates` | The 5 items offered to the model, each with title, link, score, detected topic and `parts`: the score split into `tier`, `product`, `momentum`, `groundbreaking`, `decay`, `cooldown` and `consensus`, rounded to 0.1 ([#299](https://github.com/askfredbv/bluesky-bot/pull/299), for #264). **The single most useful line in a Curator run log.** Added because a post once named Sam Altman while its link never did, and the log could not show which offered item carried him. Note the scores here are telemetry — they are *not* passed to the model, which sees only title, description and link. |
| `curator_link_realigned` | The model wrote about something other than the top-scored item, so the link card and the metrics attribution were realigned to follow it. **Its absence means the model chose item #1.** |
| `curator_chosen_url_unmatched` (WARN) | The model returned a URL that was not in the offered set (hallucinated or edited), so the run fell back to the top item rather than shipping a post whose card and text disagree. |
| `tier1_source_promoted` | The primary-source floor fired: a tier-10 item was promoted into the shortlist, displacing the lowest-scoring item not holding up another floor. Names both. |
| `hidden_gem_injected` | The research-source floor fired, same mechanics. |
| `keyword_substring_only_matches` | One line per run listing which keywords the **old** substring matching would have scored but whole-word matching does not — e.g. `app` on "mapping". Pure measurement of how much the loose rule was paying out; it does not affect any score. |
| `em_dash_detected` (WARN) | A post still contains an em-dash (or a spaced en-dash) despite the style rule. Log-only on purpose: rewriting is the model's job. Measured 0 across the 44 runs from 2026-09-13 to 10-06, which is why it was never escalated to a reject. |
| `hype_words_detected` (WARN) | A post contains a word from `BANNED_HYPE_WORDS` — either the carnival family (`amazing`, `game-changing`) or the flat corporate-LLM family (`delve`, `utilize`, `leveraging`). Log-only on daily posts; a **hard reject** on proactive replies. Also 0 across those 44 runs. |
| `fallback_provider_armed` | Logged once at startup when `ANTHROPIC_API_KEY` is set, with `anthropic_models`, `position`, `writes_by_default` (the first model in the resolved chain) and `chain_length`. **It says the rung is available, not that it ran** — `model_used` names the model that actually wrote the post. Its *absence* means the secret is missing and the chain is Gemini-only, which since 2026-10-12 also means Sonnet is silently not writing, for the posts or the mention replies. |

---

## State file corruption

If a state file (`seen_articles.json`, `replied_to.json`) becomes corrupt, the bot:
1. Tries to restore from the `.bak` backup
2. If the backup is also invalid, moves the corrupt file to `<filename>.corrupt.<timestamp>` and resets to default

The same restore runs when the main file is missing but its `.bak` survives (since v4.27.0). State recovered from a file or its backup counts as real. The empty default does not: if the Gist read also failed, the bot skips the write rather than overwrite the Gist with it.

This is logged as `json_corrupt_detected` and `json_corrupt_moved`. The run continues with a clean slate — no articles will be recognised as "seen" until the state rebuilds over subsequent runs.
