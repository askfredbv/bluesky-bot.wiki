# Scoring

Each RSS item is assigned a relevance score before ranking. The ranking then feeds **candidate selection**, which picks the 5 items handed to the model — and selection is not simply "the top 5", see [Candidate selection](#candidate-selection) below.

The model writes about **one** item from that shortlist, so the shortlist's job is to be a representative menu rather than to name a winner.

---

## The seven factors

### 1. Source tier
Each domain has a weight in `SOURCE_TIERS`. Matching is on the link's **hostname**, requiring either an exact match or a `<something>.<configured domain>` suffix — so `openai.com` also covers `developers.openai.com`, while `notopenai.com` and `openai.com.evil.example` do not match. Where several entries match, the most specific wins. Unlisted hosts default to 3.0.

| Domain | Score |
|---|---|
| anthropic.com, blog.google, deepmind.google, engineering.fb.com, huggingface.co, mistral.ai, openai.com | 10 |
| ai.stanford.edu, bair.berkeley.edu, lwn.net | 9 |
| krebsonsecurity.com, lobste.rs, magazine.sebastianraschka.com, semianalysis.com, simonwillison.net, thegradient.pub | 8 |
| blogs.nvidia.com, microsoft.com, the-decoder.com, theregister.com, vkrakovna.wordpress.com | 7 |
| techcrunch.com | 6 |
| (unlisted) | 3 |

**arXiv is not in the table and scores the 3.0 default.** An `export.arxiv.org: 8` entry existed until 2026-09-14 but never matched: the feeds are served from `export.arxiv.org` while their items link to `arxiv.org/abs/…`, and scoring reads the item's host. It was removed rather than retuned.

### 2. Product-launch signal (+5.0)
If any of these appear as a **whole word** in the title or description: `launch`, `integrated`, `available`, `feature`, `release`, `app`, `tool`, `partnership`.

### 3. Momentum bonus (+4.0)
If a name in `MOMENTUM_PRODUCTS` appears (the current flagship models). This one **is** a plain substring test, deliberately: the entries are version-qualified names like `gemini 4` or `gpt-6`, where matching inside a longer string is the intent. A test forbids unqualified bare words in that list, because a substring test over a common word would boost noise.

The list is refreshed monthly by `refresh_momentum.yml`, which opens a PR rather than pushing. That workflow silently failed its first two runs (2026-09-01 and 10-01: it installed the runtime lockfile, then called `ruff` and `pytest`, which live in the dev lockfile, and died with exit 127), so the list went a generation stale and the bonus did not fire on the Gemini 4 Argon launch. Fixed 2026-10-06.

### 4. Groundbreaking tech signal (+7.0)
If any of these appear as a **whole word**: `sota`, `benchmark`, `breakthrough`, `frontier`, `reasoning`, `efficiency`, `architecture`, `scaling`.

### Whole-word matching (factors 2 and 4)
Both keyword lists are matched with a word boundary on each side plus an optional inflection suffix (`s`, `es`, `d`, `ed`, `ing`), so `launch` also scores `launched` and `benchmark` also scores `benchmarking`. The suffix set includes a bare `d` on purpose: `released` is `release` + `d`, not `release` + `ed`.

They used to be plain substring tests. The three-letter `app`, worth +5.0, consequently fired on **application**, **mapping**, **approach**, **approximation** and **apparently** — "mapping" earned five points. Across the 105 candidate titles in the production logs for 2026-09-13 → 10-04, that removed 50 points from arXiv items against 5 points from everything else. A `keyword_substring_only_matches` log line records, per run, which keywords the old loose rule would have scored.

### 5. Time decay (−0.25 per hour, capped at −12.0)
Items older than 48 hours are excluded at fetch time. Within that window each hour of age costs 0.25 points, bounded by `TIME_DECAY_MAX`.

It was −0.5/hour until 2026-10-06, which meant an item could shed 24 points on age alone — more than three times the whole tier spread (3.0 to 10.0), so the clock outranked provenance. It did so asymmetrically, because the Curator only runs at 07:00 UTC: arXiv's nightly batch is ~3 hours old then, while a US-afternoon announcement is 9 to 15 hours old.

**Age is clamped at zero.** A feed carrying a publication date in the future (timezone bug, scheduled post leaking early) previously produced a negative age, and subtracting a negative number *awarded* points: an item dated 72 hours ahead scored 42.0 against a legitimate ceiling near 15, and would have won every run until its own timestamp caught up. The 48-hour lookback does not catch this, because it only drops items that are too old.

### 6. Topic repetition cooldown (up to −6.0, decaying with recency)
`recent_topics` holds the last 5 **posted** topic categories, oldest first. If the item's detected category appears there, it is charged once, at the distance of its **most recent** occurrence: full `TOPIC_REPEAT_PENALTY` (6.0) if it was the previous run's topic, then × `TOPIC_REPEAT_DECAY` (0.55) per run further back, and nothing once it leaves the window.

| posted | penalty |
|---|---|
| previous run | −6.00 |
| 2 runs back | −3.30 |
| 3 runs back | −1.82 |
| 4 runs back | −1.00 |
| 5 runs back | −0.55 |
| outside the window | 0 |

The base is deliberately **below** the 7-point tier spread: a diversity signal may break a tie, it may not overrule where a story came from.

This replaced a flat **−12.0** on 2026-10-06. Two faults compounded there. The penalty exceeded the entire tier spread, and `recent_topics` only ever recorded a **non**-`General` topic — so because `General` dominates the pool, the window almost never advanced and whatever landed in it applied a standing penalty indefinitely. The live list on 2026-10-06 was `['LLMs', 'Vision/Robot', 'Policy/Society', 'Compute/HW', 'LLMs']`: four of the five categories permanently suppressed, leaving only items that matched no topic keyword at all. Over three weeks, 101 of 105 candidates offered to the model were `General`, 79 of them arXiv preprints.

### 7. Consensus Synergy (+1.5 per additional source, capped)
Rewards stories that multiple independent sources found worth publishing. Two signals feed it, and the **stronger** wins:
- **Exact-URL merge:** the same article URL across multiple feeds merges its `source_feeds`.
- **Cross-publisher clustering:** the same story under *different* URLs across distinct publisher domains is detected by headline-token similarity (Jaccard) and counted — so three publishers covering one launch under three links still register as consensus. Distinct version numbers (GPT-4 vs GPT-5) block a false match; same-domain near-duplicates never inflate the count.

Bonus: `+1.5 × (sources − 1)`, capped at 4 additional sources (a story in 3 sources gets +3.0), so a wire item blasted to twenty outlets cannot dominate the ranking.

---

## Candidate selection

Ranking by score decides the order; `select_candidates` decides the shortlist. It is **not** `ranked[:5]`.

Three rules:

| rule | constant | value |
|---|---|---|
| at most this many research items | `MAX_GEM_CANDIDATES` | 2 |
| at least this many research items | `MIN_GEM_CANDIDATES` | 1 |
| at least this many primary sources, best-effort | `MIN_TIER1_CANDIDATES` | 2 |

A **research source** is any host in `HIDDEN_GEM_SOURCES` (arXiv, The Gradient, BAIR, Stanford AI, vkrakovna), matched on the hostname like the tier table. A **primary source** is one scoring `TIER1_SOURCE_SCORE` (10.0) — an AI lab's own blog, so LWN at 9 does not qualify.

Behaviour worth knowing:

- **The cap limits representation, not list length.** An arXiv-only morning is the normal case here, not the edge case; holding the cap hard would hand the model two candidates instead of five. A second pass fills the remainder with the cap released.
- **Floors never fabricate.** No primary source in the pool means none in the shortlist.
- **Floors never promote a negative-scoring item.** A floor is a diversity guarantee, not a licence to ship a bad candidate.
- **The two floors cannot starve each other** — eviction skips any item that is itself holding up a floor.
- Promotions log `tier1_source_promoted` or `hidden_gem_injected`, naming the item promoted and the one dropped.

This replaced plain Hidden Gem injection on 2026-10-06. That guaranteed arXiv a seat and guaranteed nothing to a primary source, so the asymmetry was built in: across the 21 logged Curator runs of 2026-09-13 → 10-04, **79 of 105 candidate slots were arXiv**, **13 of 21 runs offered the model nothing but arXiv**, **13 of 21 offered exactly one distinct publisher**, and only **2 of 21** offered even one primary source.

---

## Topic detection

Topics are detected by keyword matching against `TOPIC_MAP`:

| Category | Keywords |
|---|---|
| LLMs | gpt, claude, llama, reasoning, prompt, transformer, llm, gemini, mistral… |
| Vision/Robot | sora, vision, robot, humanoid, image, video… |
| Compute/HW | nvidia, h100, tpu, chip, foundry, semiconductor, blackwell… |
| Policy/Society | regulation, lawsuit, governance, open-weights, court, compliance… |
| Science/Health | biotech, drug, physics, folding, climate, discovery… |

The first category whose keywords match wins; items matching none are labelled `General`.

**`General` is recorded and penalised like any other category.** Until 2026-10-06 it was neither, and that was the defect described under factor 6 above — not a design choice. `General` is the most common label by a wide margin, so exempting it both froze the cooldown window and left the dominant arXiv flood as the only thing the scorer never penalised.
