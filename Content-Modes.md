# Content Modes

The bot has three content modes. Curator runs in the morning. The afternoon alternates Mentor and Strategist by day (since 2026-10-20), and Strategist also stands in for a morning Curator run when the news is thin. All three default to a **single post** (since v4.14).

**Where the afternoon subject comes from** (since 2026-11-16, [#276](https://github.com/askfredbv/bluesky-bot/pull/276)): first a Pioneer entry (its anniversary, or the probability roll), otherwise a news item the morning did not use, with Mentor or Strategist choosing the angle. Only when both come up empty does a topic from the mode's list stand in. The log line `afternoon_source` says which (`pioneer`, `news`, `topic_list`).

**True to the source** (since 2026-11-05, [#248](https://github.com/askfredbv/bluesky-bot/pull/248)): any post written from a news item, morning or afternoon, is checked by a second model against the title and summary the writer saw, a model from the other provider when one is configured. Background any practitioner would accept, and interpretation drawn from the source's facts, pass as long as they add no new fact. A post that claims more is written again; a run where nothing grounds posts nothing. Most posts are a single short post; a story that needs more room becomes a short thread, almost always two parts.

---

## Curator (morning, 09:00 Brussels)

Fetches from 27 AI/tech + broad-IT RSS feeds, scores and ranks items, then writes about the most consequential development.

The goal is the **"...which means"** that follows the headline — not the headline itself. A technically-literate reader should learn something they would not have noticed on their own.

**Shape**: one post by default. The model may extend to 2–3 posts only if a single story genuinely needs the extra space.

**What good looks like:**
- Lead with the finding, not the source
- Translate arXiv paper titles into plain language
- Name caveats when something is preliminary
- Avoid hype words: "groundbreaking", "revolutionary", "game-changing", "amazing", "huge"

**Persona variants** (randomly selected each run):

| Variant | Framing |
|---|---|
| `analyst` | Lead with evidence. Cite numbers or mechanisms, not vibes. |
| `explainer` | Reader is technically literate but not a specialist. Translate jargon into consequences. |
| `skeptical_reviewer` | What is the claimed result, and what did the press release bury? |

---

## Mentor (afternoon, alternate days, 19:00 Brussels)

Picks a topic from the `MENTOR_TOPICS` pool and writes a short observational post on working life. Since 2026-10-26 the pool's 21 seeds each trace back to one of Frederik's own articles on frederikvanhecke.com or askfred.be: getting things done, independence, change, procurement, data and adoption, plus five AI-practice seeds that name AI outright ([#231](https://github.com/askfredbv/bluesky-bot/pull/231)). Developer-only topics are kept out on purpose, and a test enforces it.

The target is the kind of thing that sounds like it comes from **someone who has actually been in the room** — not a life coach, not a LinkedIn influencer. Specific, observational, honest about trade-offs. Some posts can be quiet — not every observation needs to land like a lesson.

**Shape**: one post by default. Threads only when the observation genuinely can't fit.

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

## Strategist (afternoon, alternate days; also the morning fallback)

The afternoon run picks Mentor or Strategist by the parity of the date, so the two alternate exactly and a missed day cannot desynchronise them (`mode_selection_stage` in `main.py`). Before 2026-10-20 the afternoon was always Mentor and Strategist ran only as the morning fallback below.

If the morning Curator run finds fewer than 3 high-signal news items, the bot switches to Strategist mode rather than posting a thin or low-quality post.

Strategist uses the Mentor system prompt but takes a longer-horizon angle: not "what to do Monday" but "what does this look like in five years and what should someone be building toward now."

---

## Voice

All modes write in the voice of **Frederik Van Hecke** — first-person, dry, pragmatic — in two registers anchored to his own writing: **strategic-advisory** (longer, careful, no contractions) and **casual-narrative** (shorter, dry exasperation, concrete specifics). The system prompts embed verbatim examples from his Bluesky feed and longer-form articles as style anchors. Dutch was dropped in v4.21 — English only.

**Hard rules** (enforced by both prompt and a defensive trim before posting):

- **First-person, single voice.** No third-person newsletter framing ("the team is exploring…").
- **No day-of-week openers.** No "Tool Tuesday", "Failure Friday", "Sunday Reset" — the bot's clock is not the topic.
- **No reader-bait questions.** No "Thoughts?", "What's your take?", "Curious to hear…" at the end. The post stands on its own.
- **No hype words.** "Amazing", "incredible", "huge", "game-changing", "revolutionary", "mind-blowing" all banned.
- **Hashtags: default zero, max two.** Only when they're a clear topic anchor (e.g. `#AI`, `#Drupal`). Never decorative.
- **Length**: 300 chars per post (Bluesky cap). An overlong post is rejected and regenerated, never truncated, so it cannot stop mid-sentence.

The defensive trim (`_apply_voice_trim` in `src/agents.py`) catches drift if the model slips past the prompt — strips trailing reader-bait questions and teasers, and drops hashtags above the cap. It does not truncate: length is enforced at generation time and checked as a hard rule in `_validate_thread_shape`.

---

## Style memory

Before generating each post, the bot extracts repeated opening patterns and hashtags from the last 10 Bluesky posts. These are injected into the prompt as avoidance constraints so the bot doesn't fall into the same rhetorical habits run after run.

---

## Pioneer dimension (v4.15)

The afternoon run also has a curated path for tech-history facts. Designed to make the bot's feed feel like Frederik's actual interests — obscure-but-true, beautifully documented amateur cleverness, forgotten heroes, and "huh, that's how that got named?" name-origin stories.

**Selection logic** (Mentor / Strategist only — Curator is unaffected):

1. **Date match** — if today's `(month, day)` matches a `PIONEER_EVENTS_DATED` entry not in cooldown, fire it. Frame: *"On this day in YYYY, …"*.
2. **Probability fallback** — otherwise, with `PIONEER_FALLBACK_PROBABILITY = 0.5`, pick an undated entry that has not been posted yet. When every undated entry has been used, the afternoon uses the news. Lead with the detail directly — no "did you know" / "fun fact" / "TIL".
3. **Otherwise** — fall through to the normal topic pick: `MENTOR_TOPICS` for the Mentor, `SECONDARY_TOPICS` for the Strategist.

**Cooldown**: each posted entry's `id` is appended to `seen_data["pioneer_recent"]` with a timestamp. Dated entries are pruned after `PIONEER_COOLDOWN_DAYS` (60). An undated entry is never repeated ([#320](https://github.com/askfredbv/bluesky-bot/issues/320)).

**Quality bar**: every entry must clear *"huh, I didn't know that / I'd forgotten that"*. Curated by hand — not generated, not crowdsourced. Pop-history listicle material is excluded by design.

**Categories**: pioneer (people/name-origins), artifact (things that existed), project (amateur cleverness), hero (made a real dent, most devs can't name them), lore (programmer-culture in-jokes, El Reg register — witty, never mean).

**Voice**: same v4.14 rules as the rest of the bot — one post, no hype, no reader-bait, default zero hashtags. The post is written in the model's own words from the entry's facts; no moral, no link to the present.

**Checked against the entry** ([#315](https://github.com/askfredbv/bluesky-bot/pull/315)): after the voice validators, a model from the other provider (when one is configured, otherwise a different model from the same one) checks the draft against the entry's title, detail, date and link. The entry is the only evidence, so no firsts, numbers, names or quotes from memory. A rejected draft is written again; a run where no draft passes posts nothing. A copy guard also rejects a post that repeats the entry's own sentences (`PIONEER_COPY_POST_SHARE`). A long entry can leave no valid post under 300 characters with its link, so some Pioneer draws skip.

**One redraw** (v4.37.0, [#376](https://github.com/askfredbv/bluesky-bot/pull/376)): when a card yields no post, one other undated card is drawn and tried once (`pioneer_redraw`). If that fails too, the second card is posted as written, with its link, after the length and voice checks (`pioneer_card_posted`, [#392](https://github.com/askfredbv/bluesky-bot/pull/392)); only a card that fails those checks skips the run. With no other card left to draw, the first one is posted the same way. A retry also carries every earlier rejection reason ([#381](https://github.com/askfredbv/bluesky-bot/pull/381)).

**Logging**: `pioneer_post_selected` event fires when the dimension activates, with `pool` (`dated`/`undated`) and `entry_id` for downstream analysis. A rejected Pioneer draft logs `curator_grounding_failed` with the same `entry_id`.

**Feature flag**: `PIONEER_DIMENSION_ENABLED` in `config.py` for clean rollback if the format lands wrong.
