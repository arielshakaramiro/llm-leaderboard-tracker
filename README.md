# LLM Leaderboard Tracker

A self-updating record of how large language models rank against each other over time. Every week a GitHub Actions workflow pulls the official [LMArena](https://lmarena.ai) leaderboard dataset, appends any new snapshots to a CSV history, redraws the trend charts, and refreshes the tables below.

Two questions it answers at a glance:

- **Who is winning the frontier race?** The best-rated model from each of the top labs, tracked week by week.
- **How close is open-weight to proprietary?** The best open-weight model against the best proprietary model, and the size of the gap between them.

## Latest standings

<!-- LEADERBOARD_START -->
_Tracked history: Text: 183 snapshots · WebDev: 124 snapshots · Vision: 122 snapshots_

### Text Arena

Leaderboard published 2026-12-24 · change vs 2026-12-15.

| # | Δ | Model | Lab | License | Rating | 95% CI | Votes |
|--:|:-:|-------|-----|---------|-------:|:------:|------:|
| 1 | = | `GPT-6.3 Astra (Max)` | openai | Proprietary | 1548 | 1538–1557 | 5,330 |
| 2 | = | `Gemini 4 Carbon (High)` | google | Proprietary | 1539 | 1533–1546 | 14,039 |
| 3 | = | `Gemini 4 Argon (High)` | google | Proprietary | 1532 | 1527–1536 | 44,244 |
| 4 | = | `Gemini 4 Neon (xHigh)` | google | Proprietary | 1528 | 1522–1534 | 16,030 |
| 5 | ▲1 | `Claude Fable 5.1 (Max)` | anthropic | Proprietary | 1511 | 1506–1516 | 27,829 |
| 6 | ▼1 | `Claude Opus 5.5 (High)` | anthropic | Proprietary | 1510 | 1505–1515 | 25,067 |
| 7 | ▲2 | `Muse Wonder (Max)` | meta | Proprietary | 1507 | 1502–1512 | 26,825 |
| 8 | ▼1 | `Gemini 4 Hydrogen (xHigh)` | google | Proprietary | 1506 | 1500–1512 | 15,203 |
| 9 | ▼1 | `Claude Opus 5 (Max)` | anthropic | Proprietary | 1506 | 1501–1511 | 35,251 |
| 10 | 🆕 | `Gemini Helium (xHigh)` | google | Proprietary | 1504 | 1494–1514 | 5,512 |

Best open-weight model: `MiMo-V2.6-Pro` (xiaomi, MIT) at #15 with 1492.

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/text-frontier-dark.png"><img alt="Text Arena frontier race chart" src="charts/text-frontier.png"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/text-open-vs-proprietary-dark.png"><img alt="Text Arena open-weight vs proprietary chart" src="charts/text-open-vs-proprietary.png"></picture>

### WebDev Arena

Leaderboard published 2026-12-23 · change vs 2026-12-15.

| # | Δ | Model | Lab | License | Rating | 95% CI | Votes |
|--:|:-:|-------|-----|---------|-------:|:------:|------:|
| 1 | = | `GPT-6.3 Astra (Max)` | openai | Proprietary | 1938 | 1920–1957 | 2,226 |
| 2 | 🆕 | `Claude Opus 5.6 (High)` | anthropic | Proprietary | 1853 | 1832–1874 | 1,374 |
| 3 | ▼1 | `Claude Opus 5.5 (Max)` | anthropic | Proprietary | 1820 | 1810–1829 | 6,724 |
| 4 | ▼1 | `Claude Fable 5.2 (xHigh)` | anthropic | Proprietary | 1815 | 1803–1827 | 3,696 |
| 5 | 🆕 | `Kimi K3.2 Flash (Max)` | moonshot | Proprietary | 1780 | 1761–1798 | 1,421 |
| 6 | ▼2 | `GPT-6.2 Astra (Max)` | openai | Proprietary | 1779 | 1769–1790 | 4,516 |
| 7 | ▼2 | `Claude Sonnet 5.5 (xHigh)` | anthropic | Proprietary | 1771 | 1763–1779 | 8,872 |
| 8 | ▼2 | `GPT-6 Astra (Max)` | openai | Proprietary | 1766 | 1758–1773 | 11,357 |
| 9 | ▼1 | `Gemini 4 Neon (xHigh)` | google | Proprietary | 1762 | 1752–1771 | 5,166 |
| 10 | ▼3 | `Gemini 4 Carbon (High)` | google | Proprietary | 1758 | 1749–1768 | 5,538 |

Best open-weight model: `DeepSeek-V4.1-Flash-20261214 (Max)` (deepseek, MIT) at #20 with 1701.

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/webdev-frontier-dark.png"><img alt="WebDev Arena frontier race chart" src="charts/webdev-frontier.png"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/webdev-open-vs-proprietary-dark.png"><img alt="WebDev Arena open-weight vs proprietary chart" src="charts/webdev-open-vs-proprietary.png"></picture>

### Vision Arena

Leaderboard published 2026-12-23 · change vs 2026-11-25.

| # | Δ | Model | Lab | License | Rating | 95% CI | Votes |
|--:|:-:|-------|-----|---------|-------:|:------:|------:|
| 1 | 🆕 | `GPT-6.3 Astra (Max)` | openai | Proprietary | 1380 | 1359–1400 | 1,080 |
| 2 | ▼1 | `Claude Fable 5 (High)` | anthropic | Proprietary | 1326 | 1319–1332 | 15,297 |
| 3 | ▼1 | `Claude Fable 5.1 (Max)` | anthropic | Proprietary | 1322 | 1314–1329 | 9,202 |
| 4 | ▼1 | `Claude Opus 5.5 (High)` | anthropic | Proprietary | 1320 | 1312–1328 | 8,369 |
| 5 | 🆕 | `Muse Wonder (Max)` | meta | Proprietary | 1320 | 1312–1329 | 8,464 |
| 6 | = | `Gemini 3.8 Flash (High)` | google | Proprietary | 1318 | 1311–1324 | 15,973 |
| 7 | ▼2 | `Claude Opus 5 (High)` | anthropic | Proprietary | 1318 | 1311–1324 | 19,030 |
| 8 | ▼1 | `Claude Opus 4.6 (High)` | anthropic | Proprietary | 1315 | 1309–1322 | 21,898 |
| 9 | ▼5 | `Claude Opus 4.7` | anthropic | Proprietary | 1315 | 1309–1321 | 27,253 |
| 10 | ▼1 | `Claude Opus 4.7 (High)` | anthropic | Proprietary | 1314 | 1307–1320 | 22,352 |

Best open-weight model: `DeepSeek-V4.1-Flash-20261214 (Max)` (deepseek, MIT) at #23 with 1301.

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/vision-frontier-dark.png"><img alt="Vision Arena frontier race chart" src="charts/vision-frontier.png"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/vision-open-vs-proprietary-dark.png"><img alt="Vision Arena open-weight vs proprietary chart" src="charts/vision-open-vs-proprietary.png"></picture>

<!-- LEADERBOARD_END -->

## How it works

```
LMArena dataset (Hugging Face) ──► normalize + filter ──► data/<arena>.csv ──► charts/*.png + README
```

1. **Fetch.** Downloads the `full` split of [`lmarena-ai/leaderboard-dataset`](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) for each tracked arena (Text, WebDev, Vision).
2. **Normalize.** Keeps the `overall` category and the top 150 models of each snapshot, and maps the slightly different column names used by different arenas onto one schema.
3. **Merge.** Adds only snapshots that are not in the CSV yet. Because the whole history is checked every run, a missed week fills itself in.
4. **Render.** Draws two charts per arena, each in a light and a dark version (GitHub shows the one matching your theme).
5. **Publish.** Rewrites the section above. If LMArena published nothing new, no file changes and no commit is made.

## Data

| File | Contents |
|------|----------|
| `data/text.csv`, `data/webdev.csv`, `data/vision.csv` | `date, model, organization, license, rating, rating_lower, rating_upper, votes, rank` |
| `charts/<arena>-frontier.png` | Best rating per lab over the last 12 months |
| `charts/<arena>-open-vs-proprietary.png` | Best open-weight vs best proprietary model |

**Open-weight** means any license other than `Proprietary` in the dataset (Apache 2.0, MIT, Llama, Modified MIT, and similar). **Rating** is LMArena's Elo-style score from human preference votes, with a 95% confidence interval. Models whose intervals overlap are statistically tied.

The CSVs are plain files, so you can load them straight into pandas:

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/arielshakaramiro/llm-leaderboard-tracker/main/data/text.csv")
```

### Why not the Hugging Face Open LLM Leaderboard?

It was retired by Hugging Face in 2025 and its results are archived, so there is no new data to track. LMArena is the actively maintained leaderboard with an official, versioned dataset.

## Run it yourself

```bash
pip install -r requirements.txt
python tracker.py
```

Requires Python 3.10+. No API keys needed, the dataset is public.

## Customize

Edit `config.json`:

- `arenas`: which arenas to track. Other available ones include `search`, `document`, `text_to_image`, `image_edit`, `text_to_video`, and `agent`.
- `history_start`: how far back the CSV history goes.
- `chart_days`: the time window shown in the charts.
- `frontier_orgs`: how many labs appear in the frontier chart.
- `org_colors`: a fixed color slot (1–8) per lab, so a lab keeps the same color across every chart and every week.

## License

Code: MIT. Leaderboard data: © LMArena, distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) via the [Arena leaderboard dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).
