# Scoring

Each RSS item is assigned a relevance score before ranking. The score determines which items make it into the top 5 candidates passed to the model.

---

## The seven factors

### 1. Source tier
Each domain has a weight in `SOURCE_TIERS`, matched against the item's domain (so `openai.com` also covers `developers.openai.com`). Unlisted domains default to 3.0.

| Domain | Score |
|---|---|
| openai.com, anthropic.com, deepmind.google, blog.google, huggingface.co, mistral.ai, engineering.fb.com | 10 |
| bair.berkeley.edu, ai.stanford.edu, lwn.net | 9 |
| export.arxiv.org, thegradient.pub, magazine.sebastianraschka.com, simonwillison.net, semianalysis.com, krebsonsecurity.com, lobste.rs | 8 |
| the-decoder.com, microsoft.com, theregister.com, blogs.nvidia.com, vkrakovna.wordpress.com | 7 |
| techcrunch.com, hnrss.org | 6 |
| (unlisted) | 3 |

### 2. Product-launch signal (+5.0)
If any of these keywords appear in the title or description: `launch`, `integrated`, `available`, `feature`, `release`, `app`, `tool`, `partnership`.

### 3. Momentum bonus (+4.0)
If a name in `MOMENTUM_PRODUCTS` appears (current flagship models). The list is refreshed monthly by `refresh_momentum.yml`, which opens a PR.

### 4. Groundbreaking tech signal (+7.0)
If any of these keywords appear: `sota`, `benchmark`, `breakthrough`, `frontier`, `reasoning`, `efficiency`, `architecture`, `scaling`.

### 5. Time decay (−0.5 per hour)
Items older than 48 hours are excluded at fetch time. Within that window, every hour of age costs 0.5 points.

### 6. Topic diversity penalty (−12.0)
If the item's detected topic category (LLMs, Vision/Robot, Compute/HW, Policy/Society, Science/Health) matches one of the last 5 posted topics, it takes a heavy penalty. This prevents the bot from covering the same theme multiple days in a row.

### 7. Consensus Synergy (+1.5 per additional source, capped)
Rewards stories that multiple independent sources found worth publishing. Two signals feed it, and the **stronger** wins:
- **Exact-URL merge:** the same article URL across multiple feeds merges its `source_feeds`.
- **Cross-publisher clustering:** the same story under *different* URLs across distinct publisher domains is detected by headline-token similarity (Jaccard) and counted — so three publishers covering one launch under three links still register as consensus. Distinct version numbers (GPT-4 vs GPT-5) block a false match; same-domain near-duplicates never inflate the count.

Bonus: `+1.5 × (sources − 1)`, capped at 4 additional sources (a story in 3 sources gets +3.0), so a wire item blasted to twenty outlets cannot dominate the ranking.

---

## Hidden Gem injection

After scoring and ranking, the bot checks whether any of the top 5 items come from a `HIDDEN_GEM_SOURCES` domain (arXiv, The Gradient, BAIR, Stanford AI, and vkrakovna). If none do, it scans the rest of the ranked list for the first such item and swaps it into the last slot of the top 5.

This ensures that research papers are not consistently crowded out by product launches and press releases.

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

Items that match no category are labelled `General` and never penalised.
