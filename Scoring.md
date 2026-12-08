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

**arXiv is not in the table and scores the 3.0 default** — its feeds are served from `rss.arxiv.org` (`export.arxiv.org` until #353, December 2026) but its items link to `arxiv.org/abs/…`, and scoring reads the item's host.

### 2. Product-launch signal (+5.0)
If any of these appear as a **whole word** in the title or description: `launch`, `integrated`, `available`, `feature`, `release`, `app`, `tool`, `partnership`.

### 3. Momentum bonus (+4.0)
If a name in `MOMENTUM_PRODUCTS` appears (the current flagship models). This one **is** a plain substring test, deliberately: the entries are version-qualified names like `gemini 4` or `gpt-6`, where matching inside a longer string is the intent. A test forbids unqualified bare words in that list, because a substring test over a common word would boost noise.

The list is refreshed on demand by `refresh_momentum.yml` (a manual run since 2026-11-16, #254), which opens a PR rather than pushing.

### 4. Groundbreaking tech signal (+7.0)
If any of these appear as a **whole word**: `sota`, `benchmark`, `breakthrough`, `frontier`, `reasoning`, `efficiency`, `architecture`, `scaling`.

Not for research sources (`HIDDEN_GEM_SOURCES`, arXiv et al.): abstracts are written in these words, so the best paper of the day always carried the +7 and topped the menu ([#294](https://github.com/askfredbv/bluesky-bot/pull/294)).

### Whole-word matching (factors 2 and 4)
Both keyword lists are matched with a word boundary on each side plus an optional inflection suffix (`s`, `es`, `d`, `ed`, `ing`), so `launch` also scores `launched` and `benchmark` also scores `benchmarking`. The suffix set includes a bare `d` on purpose: `released` is `release` + `d`, not `release` + `ed`.

A `keyword_substring_only_matches` log line records, per run, any keyword the older substring rule would have scored but this one does not.

### 5. Time decay (−0.25 per hour, capped at −12.0)
Items older than 48 hours are excluded at fetch time. Within that window each hour of age costs 0.25 points, bounded by `TIME_DECAY_MAX`.

**Age is clamped at zero**, so a feed carrying a future publication date is treated as brand new rather than better than new. The 48-hour lookback does not catch that case: it only drops items that are too old.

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

**`General` is recorded and penalised like any other category**, which matters because it is by far the most common label.
