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
| Afternoon | 17:00 / 18:00 UTC | Mentor or Strategist, alternating by day (since 2026-10-20) |

Times are anchored to Belgian local time (09:00 / 19:00), so the **UTC** times shift by an hour with daylight saving. The cron-job.org jobs follow DST on their own: each job is set in its own timezone, **Europe/London**, which changes clocks on the same days as Brussels. Enter times in London time there: 18:00 London is 19:00 Brussels, all year.

**Afternoon-slot test, 2026-10-26 to 2026-11-24.** The afternoon run moved from 16:30 to 19:00 Brussels for four weeks, to test whether a US-daytime slot raises follower inflow ([#229](https://github.com/askfredbv/bluesky-bot/pull/229)). The readout and its pass/fail rule are in [#230](https://github.com/askfredbv/bluesky-bot/issues/230). If it is reverted, the afternoon job goes back to 15:30 London.

---

## Missed-run monitor

`schedule-health.yml` runs daily at 18:45 UTC and fails if `daily_post.yml` received fewer than 2 `workflow_dispatch` runs in the previous 24 hours. 18:45 sits after the afternoon run under both the old and the new times, summer and winter. GitHub fires it late (2½–4 hours on the runs checked on 2026-10-26), which is harmless here.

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
