# AskFred Bot — Wiki

An automated bot that posts to **Bluesky** (@askfred.be) and **Mastodon** — twice a day, two different modes. Default shape is a single short post; threads only when the content needs them.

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

- **Version**: v4.21.1
- **Morning run**: 07:00 UTC (summer) / 08:00 UTC (winter) — Curator (AI/tech news, single post by default)
- **Afternoon run**: 14:30 UTC (summer) / 15:30 UTC (winter) — Mentor (career/work-life observation, with curated pioneer / "on this day" facts ~2–3x/week)
- **Voice**: first-person, dry, in two registers (strategic-advisory / casual-narrative) anchored to Frederik's own writing; no day-of-week openers, no reader-bait questions, no hype words, default zero hashtags (max 2)
- **Model**: `gemini-3.5-flash` primary, with a 5-model fallback chain (`→ gemini-2.5-pro → gemini-2.5-flash → gemini-1.5-flash-latest → gemma-3-27b-it`) pruned to what the API offers at startup
- **Image model**: `gemini-3.1-flash-image` — Mentor/Strategist only, 50% probability (two-step: Gemini drafts the visual prompt, then the image model renders)
- **Languages**: English only (Dutch dropped in v4.21 — tech Bluesky is English-dominant)
- **Platforms**: Bluesky + Mastodon posted concurrently
- **RSS feeds**: 29 across arXiv, research labs (BAIR, Stanford AI, The Gradient), newsletters, tech press (The Register), and broad IT (LWN, Krebs, Lobsters, HN)
- **Proactive replies (Phase 4b)**: built but dormant — human-gated, activated manually
- **Telemetry**: `post_metrics.json`, `feed_health.json`, `growth.json` (follower snapshots) in a private Gist
- **Scheduling**: Triggered by cron-job.org via `workflow_dispatch`
- **Tests**: 422 passing
- **Rich text**: Bluesky facets make URLs and hashtags clickable
- **Mastodon image parity**: Mentor/Strategist images attach to both platforms
- **Session caching**: Bluesky session string cached in Gist — warm runs skip the credential login
