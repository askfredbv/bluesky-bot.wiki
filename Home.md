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

- **Version**: v4.15.2
- **Morning run**: 09:00 UTC — Curator (AI/tech news, single post by default)
- **Afternoon run**: 15:30 UTC — Mentor (career/work-life observation, with curated pioneer / "on this day" facts ~3x/week)
- **Voice**: first-person, dry, no day-of-week openers, no reader-bait questions, no hype words, max 2 hashtags (default zero)
- **Model**: Gemini 2.5 Flash (with 3-model fallback chain; list pruned to what the API actually offers at startup)
- **Image model**: Imagen 3 (`imagen-3.0-generate-002`) — Mentor/Strategist only, 50% probability
- **Languages**: English / Dutch — chosen at random per run (50/50)
- **Platforms**: Bluesky + Mastodon posted concurrently
- **RSS feeds**: 25 feeds across arXiv, research labs (BAIR, Stanford AI, The Gradient), newsletters, and tech press (incl. The Register software feed)
- **Scheduling**: Triggered by cron-job.org via `workflow_dispatch`
- **Tests**: 170 passing
- **Rich text**: Bluesky facets make URLs and hashtags clickable
- **Mastodon image parity**: Mentor/Strategist images attach to both platforms
- **Session caching**: Bluesky session string cached in Gist — warm runs skip the credential login
