# AskFred Bot — Wiki

An automated bot that posts daily threads to **Bluesky** (@askfred.be) and **Mastodon** — twice a day, two different modes.

---

## Pages

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Pipeline stages, data flow, file structure |
| [Content Modes](Content-Modes) | Curator, Mentor, and Strategist modes |
| [Scoring](Scoring) | How RSS items are ranked and selected |
| [Configuration](Configuration) | All config knobs and environment variables |
| [Scheduling](Scheduling) | cron-job.org setup and GitHub Actions |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |

---

## Quick facts

- **Version**: v4.8.0
- **Morning run**: 09:00 UTC — Curator (AI/tech news digest)
- **Afternoon run**: 15:30 UTC — Mentor (career/work-life advice)
- **Model**: Gemini 2.5 Flash (with 3-model fallback chain)
- **Platforms**: Bluesky + Mastodon posted concurrently
- **Scheduling**: Triggered by cron-job.org via `workflow_dispatch`
- **Tests**: 76 passing
