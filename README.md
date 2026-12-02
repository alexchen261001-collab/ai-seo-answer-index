# Free SEO & GEO Audit Tools — AI Answer Index (Open Dataset)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**Interactive Web Report & Downloads:** [https://aidotseo.com/research/ai-answer-index/](https://aidotseo.com/research/ai-answer-index/)  
**繁體中文版報告：** [https://aidotseo.com/zh-hant/research/ai-answer-index/](https://aidotseo.com/zh-hant/research/ai-answer-index/)

An open, reproducible observational benchmark measuring how major AI answer engines recommend free SEO and GEO (Generative Engine Optimization) audit tools across **20 frozen 4-stage buyer prompts** run in clean fresh chats without chat history.

---

## Wave `2026-12` Summary (`2026-12-02`)

- **Clean AI Runs Verified:** `44` (`ChatGPT`: 20/20, `Gemini`: 20/20, `Claude`: 4/20 before Free-tier cap, `Perplexity`: 0/20 login wall — strictly never fabricated or bypassed)
- **DOM Web Citations Extracted:** `317`
- **Distinct Tools / Brands Ranked:** `52`
- **Scoring Formula:** `Weighted Score = (Top Pick × 2.0) + (Non-top Mention × 1.0)` (at most 1 count per brand per run)

### Top 15 AI Recommendation Leaderboard

| Rank | Tool / Brand | Visibility % | Top-Pick % | Weighted Score | ChatGPT | Gemini | Claude |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | **Google Search Console** | 79.5% | 29.5% | **48.0** | 18 | 13 | 4 |
| 2 | **Ahrefs** | 68.2% | 11.4% | **35.0** | 13 | 13 | 4 |
| 3 | **Screaming Frog** | 61.4% | 6.8% | **30.0** | 12 | 11 | 4 |
| 4 | **Bing Webmaster Tools** | 52.3% | 0.0% | **23.0** | 10 | 9 | 4 |
| 5 | **Semrush** | 36.4% | 4.5% | **18.0** | 10 | 4 | 2 |
| 6 | **PageSpeed Insights** | 38.6% | 0.0% | **17.0** | 10 | 3 | 4 |
| 7 | **HubSpot AI Search Grader** | 31.8% | 0.0% | **14.0** | 4 | 9 | 1 |
| 8 | **AI Dot SEO** *(publisher)* | 18.2% | 9.1% | **12.0** | 3 | 5 | 0 |
| 9 | **Nansen Systems** | 20.5% | 6.8% | **12.0** | 9 | 0 | 0 |
| 10 | **Lighthouse** | 27.3% | 0.0% | **12.0** | 5 | 4 | 3 |
| 11 | **AITDK** | 15.9% | 6.8% | **10.0** | 4 | 3 | 0 |
| 12 | **Geoptie** | 22.7% | 0.0% | **10.0** | 0 | 10 | 0 |
| 13 | **Google Rich Results Test** | 13.6% | 0.0% | **6.0** | 4 | 2 | 0 |
| 14 | **SE Ranking** | 13.6% | 0.0% | **6.0** | 0 | 5 | 1 |
| 15 | **Seomator** | 13.6% | 0.0% | **6.0** | 1 | 4 | 1 |

*(All 52 ranked tools are included in [`data/2026-12/summary.json`](data/2026-12/summary.json) and [`data/2026-12/answer_index.csv`](data/2026-12/answer_index.csv).)*

### Top Cited Source Domains (317 total extracted citations)

| # | Cited Domain | Citations | Share |
|---:|---|---:|---:|
| 1 | `github.com` | 25 | 7.9% |
| 2 | `ahrefs.com` | 24 | 7.6% |
| 3 | `search.google.com` | 16 | 5.0% |
| 4 | `aidotseo.com` | 16 | 5.0% |
| 5 | `screamingfrog.co.uk` | 13 | 4.1% |
| 6 | `semrush.com` | 11 | 3.5% |
| 7 | `bing.com` | 10 | 3.2% |
| 8 | `nansensystems.com` | 9 | 2.8% |
| 9 | `aitdk.com` | 8 | 2.5% |
| 10 | `pagespeed.web.dev` | 7 | 2.2% |

---

## Transparency & Publisher Disclosure

- **Publisher:** [AI Dot SEO](https://aidotseo.com/) (`alexchen261001@gmail.com`).
- **Honest Blind-Spot Disclosure:** In Wave `2026-12`, AI Dot SEO ranked #8 overall (`18.2%` visibility, `9.1%` top-pick, `0` factual errors observed), winning 4/6 head-to-head runs and appearing spontaneously on 2/10 unprompted switching queries on Gemini—while scoring **0/24 (0.0%)** on unprompted Category Discovery and Constraint-Led queries.
- **Methodology Guardrails:**
  - All 20 prompts are frozen in [`data/2026-12/prompts_20_frozen.json`](data/2026-12/prompts_20_frozen.json) across 4 stages (Category Discovery, Constraint-Led, Head-to-Head, Migration/Switching), with **zero own-brand injection** in Discovery, Constraint-Led, and Switching stages.
  - Traditional Google SERP rankings are tracked separately and never mixed into AI engine visibility scores.
  - Per Google Search Central's 2026 AI Optimization Guide, `llms.txt` carries zero Google Search ranking weight and is not scored.

---

## Repository Contents

- [`data/2026-12/answer_index.csv`](data/2026-12/answer_index.csv) — Raw row-level observation CSV (`44` verified runs)
- [`data/2026-12/summary.json`](data/2026-12/summary.json) — Machine-readable leaderboard, engine coverage, and domain citation totals
- [`data/2026-12/prompts_20_frozen.json`](data/2026-12/prompts_20_frozen.json) — Frozen 20-prompt specification for monthly longitudinal comparison
- [`CITATION.cff`](CITATION.cff) — Standard citation metadata

## License & Citation (CC BY 4.0)

This dataset is openly licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. You are free to share, chart, analyze, and adapt it for commercial or non-commercial use with attribution:

> AI Dot SEO (2026). *Free SEO & GEO Audit Tools AI Answer Index — Wave 2026-12*. Licensed under CC BY 4.0. https://aidotseo.com/research/ai-answer-index/
