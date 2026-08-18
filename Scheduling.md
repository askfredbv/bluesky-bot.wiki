# Scheduling

The bot runs twice a day. Timing is handled by **cron-job.org**, which triggers the GitHub Actions workflow via `workflow_dispatch` at the exact scheduled minute.

---

## Why not GitHub Actions native cron?

GitHub's built-in `schedule` cron can be delayed by up to an hour during periods of high infrastructure load. For a social media bot, an 08:00 post arriving at 09:15 is noticeable. cron-job.org fires an HTTP request at the exact minute, which queues the GitHub Actions runner immediately — typically picking up within 30–60 seconds.

---

## Schedule

| Run | Time (summer / winter) | Mode |
|---|---|---|
| Morning | 07:00 / 08:00 UTC | Curator — AI/tech news digest |
| Afternoon | 14:30 / 15:30 UTC | Mentor — career/work-life advice |

Times are anchored to Belgian local time (09:00 / 16:30 CET·CEST), so the **UTC** times shift by an hour with daylight saving. Keep the cron-job.org triggers in sync when DST changes.

---

## How it works

cron-job.org sends a `POST` request to the GitHub API at each scheduled time:

```
POST https://api.github.com/repos/askfredbv/bluesky-bot/actions/workflows/daily_post.yml/dispatches
Authorization: Bearer <github_token>
Accept: application/vnd.github+json
X-GitHub-Api-Version: 2022-11-28

{"ref": "main"}
```

A `204 No Content` response means GitHub accepted the trigger. The Actions runner picks it up within seconds.

---

## GitHub token requirements

The token used by cron-job.org needs:
- **Repository access**: `bluesky-bot` only (fine-grained token)
- **Permissions**: Repository permissions → Actions → **Read and write**

Regenerate the token if you get `401 Unauthorized` responses in the cron-job.org execution history.

---

## Manual trigger

You can trigger a run at any time from the GitHub UI:

**Actions → Daily Bluesky Post → Run workflow → Run workflow**

Or via the CLI:
```bash
gh workflow run daily_post.yml
```

---

## Pre-post jitter

Each run waits a random delay before posting (configured via env vars in the workflow):

| Variable | Value in CI | Description |
|---|---|---|
| `POST_JITTER_MIN_SECONDS` | `30` | Minimum delay |
| `POST_JITTER_MAX_SECONDS` | `300` | Maximum delay (up to 5 min) |

This makes the posting time slightly unpredictable, which looks more natural and avoids the exact-clock-minute pattern that bots are known for.
