# AskFred Bot — Wiki

An automated bot that posts to **Bluesky** (@askfred.be) and **Mastodon** — twice a day, two different modes. Most posts are a single short post; a story that needs more room becomes a short thread, almost always two parts.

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

- **Version**: v4.31.0
- **Morning run**: 09:00 Brussels, i.e. 07:00 UTC (summer) / 08:00 UTC (winter) — Curator (AI/tech news, single post by default)
- **Afternoon run**: 19:00 Brussels, i.e. 17:00 UTC (summer) / 18:00 UTC (winter) — Mentor and Strategist on alternate days (career/work-life observation or a longer-horizon take, with curated pioneer / "on this day" facts ~2–3x/week). Moved from 16:30 Brussels on 2026-10-26 for a four-week test, see [Scheduling](Scheduling)
- **Voice**: first-person, dry, in two registers (strategic-advisory / casual-narrative) anchored to Frederik's own writing; no day-of-week openers, no reader-bait questions, no hype words, default zero hashtags (max 2)
- **Model**: `claude-sonnet-5-5` primary, then `→ claude-haiku-5-5 → gemini-3.7-flash → gemini-3.5-flash → gemini-2.5-pro → gemini-2.5-flash`. The Gemini part of the chain is pruned to what the API offers at startup; the Anthropic part is spliced in afterwards. **Kept 2026-10-26** after a trial opened 2026-10-12 ([#228](https://github.com/askfredbv/bluesky-bot/pull/228)) — the basis is craft, not metrics: Frederik prefers how Claude writes. Revert is still one word, `ANTHROPIC_CHAIN_POSITION = "fallback"`, which restores Gemini-first. With `ANTHROPIC_API_KEY` unset or revoked the chain silently becomes Gemini-only and keeps posting, so a dead key shows up only in the `model_used` log line
- **Image model**: `gemini-3.1-flash-image`, 85% probability, for the Mentor/Strategist post image and for the Curator fallback card image used when an article has no usable OG thumbnail (two-step: Gemini drafts the visual prompt, then the image model renders). **Entirely Gemini and unaffected by the text chain above** — `generate_post_image` takes the Gemini key directly and never consults the model chain, so Claude writes the words and Gemini still draws the picture. The visual prompt is crafted *from the post text*, so the images follow whichever voice is writing. The no-text/no-people constraints are appended to the finished prompt, so they reach the model that DRAWS — until v4.31.0 they were given only to the model that WROTE the prompt, and post images carried rendered captions for six months
- **Languages**: English only (Dutch dropped in v4.21 — tech Bluesky is English-dominant)
- **Platforms**: Bluesky + Mastodon posted concurrently
- **Mastodon copy**: the same post, plus three platform mechanics: the source link on Curator posts when the text lacks it, "1/2", "2/2" on thread parts, and 1–2 discovery hashtags on the root post. The Bluesky copy is untouched.
- **RSS feeds**: 27 across arXiv, research blogs (Microsoft Research, Sebastian Raschka), vendor blogs (Google, OpenAI, Mistral, NVIDIA, Meta), tech press (The Register), and broad IT (LWN, Krebs, Lobsters, Hacker News)
- **Proactive replies (Phase 4b)**: built but dormant — human-gated, activated manually
- **Telemetry**: `post_metrics.json`, `feed_health.json`, `growth.json` (follower snapshots) in a private Gist
- **Scheduling**: Triggered by cron-job.org via `workflow_dispatch`
- **Tests**: 1326 passing; CI gates on ruff, mypy (`src`, `main.py`, `scripts`), 80% coverage, zizmor on the workflows, and a check that no state file is ever tracked by git
- **Rich text**: Bluesky facets make URLs and hashtags clickable
- **Mastodon image parity**: Mentor/Strategist images attach to both platforms
- **Session caching**: Bluesky session string cached in Gist — warm runs skip the credential login
