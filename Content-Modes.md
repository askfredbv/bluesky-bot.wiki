# Content Modes

The bot has three content modes. Two run on schedule; one is a fallback.

---

## Curator (08:00 UTC)

Fetches from 17 AI/tech RSS feeds, scores and ranks items, then writes a 3–5 post thread on the most consequential developments.

The goal is the **"...which means"** that follows the headline — not the headline itself. A technically-literate reader should learn something they would not have noticed on their own.

**What good looks like:**
- Lead with the finding, not the source
- Translate arXiv paper titles into plain language
- Name caveats when something is preliminary
- Avoid hype words: "groundbreaking", "revolutionary", "game-changing"

**Persona variants** (randomly selected each run):

| Variant | Framing |
|---|---|
| `analyst` | Lead with evidence. Cite numbers or mechanisms, not vibes. |
| `explainer` | Reader is technically literate but not a specialist. Translate jargon into consequences. |
| `skeptical_reviewer` | What is the claimed result, and what did the press release bury? |

---

## Mentor (14:30 UTC)

Picks a topic from the `SECONDARY_TOPICS` pool and writes a short thread of practical career or work-life advice.

The target is advice that sounds like it comes from **someone who has actually been in the room** — not a life coach, not a LinkedIn influencer. Specific, observational, honest about trade-offs.

**What good looks like:**
- Specific beats generic ("The first 10 minutes of a retro set the tone for the next six weeks")
- Name the tension rather than resolving it neatly
- Observational framing over prescriptive ("The pattern I have seen most often...")

**Persona variants** (randomly selected each run):

| Variant | Framing |
|---|---|
| `pragmatic_operator` | Concrete and operational. Trade-offs, gotchas, the actual next step. |
| `calm_coach` | Reflective and steady. Acknowledge the hard thing is hard, then offer something useful. |
| `systems_thinker` | Zoom out. Connect the tactical situation to the longer arc. |

---

## Strategist (fallback)

If the morning Curator run finds fewer than 3 high-signal news items, the bot switches to Strategist mode rather than posting a thin or low-quality thread.

Strategist uses the Mentor system prompt but takes a longer-horizon angle: not "what to do Monday" but "what does this look like in five years and what should someone be building toward now."

---

## Voice

All three modes write in the voice of **Frederik Van Hecke** — direct, pragmatic, dry. The system prompts include verbatim examples from his writing as style anchors for the model:

- Short punchy sentences for emphasis, mixed with longer ones
- Dry understatement over enthusiasm
- No corporate throat-clearing — lead with the point
- Hashtags: CamelCase only, 1–2 maximum, at the end of the last post only

---

## Style memory

Before generating each thread, the bot extracts repeated opening patterns and hashtags from the last 10 Bluesky posts. These are injected into the prompt as avoidance constraints so the bot doesn't fall into the same rhetorical habits run after run.
