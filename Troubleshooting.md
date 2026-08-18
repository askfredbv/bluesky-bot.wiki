# Troubleshooting

---

## Bluesky 429 rate-limit error

**Cause**: Bluesky returned HTTP 429 (Too Many Requests) on a `send_post` or `upload_blob` call.

**Behaviour**: The `retry_with_backoff` decorator detects the 429 and waits at least 60 seconds per retry attempt (or the value in the `Retry-After` response header when present), up to `RATE_LIMIT_MAX_RETRIES` (3) attempts. Each retry is logged as `rate_limit_hit`. If all retries are exhausted, `rate_limit_exhausted` is logged and Bluesky is skipped for that run.

**Fix**: Usually self-healing — the next scheduled run will succeed once the rate limit window resets.
1. Search the Actions log for `rate_limit_hit` to confirm it was a 429 and see the wait times
2. If `rate_limit_exhausted` appears consistently across multiple runs, you may be hitting a sustained rate limit — consider reducing `REPLY_CAP_PER_RUN` in `src/config.py` or widening the `MENTION_REPLY_MIN/MAX_DELAY_SECONDS` range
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

**Fix**: The `generate_content` function uses `i.get('description', '')` — if you see this error on a custom branch, check that `fetch_single_feed` is returning `description` (not `summary`) in the item dict.

---

## Post cut off mid-word

**Cause**: Old versions used a hard character-position split. Fixed in v4.7.0.

**Fix**: Ensure you are on v4.7.0 or later. The `_split_and_constrain_posts` function in `src/broadcasters.py` now uses `rfind(' ')` for word-boundary splitting.

---

## Content sounds generic / corporate

**Cause**: System prompts in `src/config.py` may have been reverted or overwritten.

**Fix**: Verify `STYLE_GUIDELINES` contains the verbatim style reference quotes and that `SYSTEM_INSTRUCTIONS_CURATOR` / `SYSTEM_INSTRUCTIONS_MENTOR` include `{STYLE_GUIDELINES}`.

---

## All models failing — generic fallback post appearing

**Cause**: Gemini API quota exhausted across all models in `GEMINI_MODEL_PRIORITY`.

**Fix**:
1. Check Google AI Studio for quota status
2. The bot will try `gemini-3.5-flash → gemini-2.5-pro → gemini-2.5-flash → gemini-1.5-flash-latest → gemma-3-27b-it` before giving up
3. If every model fails, the run logs `model_unavailable` events and skips the run cleanly (no placeholder post) — check GitHub Actions logs for which model failed and why

---

## Mastodon posts not appearing

**Cause**: `MASTODON_ACCESS_TOKEN` or `MASTODON_API_BASE_URL` secret missing or invalid.

**Fix**: Mastodon is optional — if the secret is missing or the post fails, Bluesky still posts. Check the Actions log for `broadcast_task_failed` with `platform: mastodon`. Re-generate the access token in your Mastodon instance settings.

---

## `requirements.txt` out of sync CI failure

**Cause**: `requirements.in` was edited but `requirements.txt` was not regenerated.

**Fix**:
```bash
pip install pip-tools
pip-compile --no-header --no-annotate --strip-extras --output-file requirements.txt requirements.in
git add requirements.txt && git commit -m "Regenerate requirements.txt"
```

---

## Test coverage gate failing

**Cause**: New code added to `src/utils.py` or other modules without corresponding tests, dropping total coverage below 70%.

**Fix**: Either add tests for the new paths, or — if the code is network/IO-heavy and untestable in unit tests — review whether the gate threshold is still appropriate in `tests.yml` (`--cov-fail-under=70`).

---

## Bot re-posting articles it already covered

**Cause**: State is not persisting between runs — `seen_articles.json` is starting empty on every run.

**Fix**:
1. Confirm `GIST_ID` and `GIST_TOKEN` are set as repo secrets
2. Check the Actions log for `gist_state_read_failed` or `gist_state_save_failed` events
3. Common causes: token expired, wrong Gist ID, PAT missing `gist` scope
4. Regenerate the PAT at GitHub → Settings → Developer settings → Fine-grained tokens and ensure the `Gists: Read and write` permission is ticked

---

## State file corruption

If a state file (`seen_articles.json`, `replied_to.json`, `runtime_state.json`) becomes corrupt, the bot:
1. Tries to restore from the `.bak` backup
2. If the backup is also invalid, moves the corrupt file to `<filename>.corrupt.<timestamp>` and resets to default

This is logged as `json_corrupt_detected` and `json_corrupt_moved`. The run continues with a clean slate — no articles will be recognised as "seen" until the state rebuilds over subsequent runs.
