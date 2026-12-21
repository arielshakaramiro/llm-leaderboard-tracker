# LLM Leaderboard Tracker

A self-updating record of how large language models rank against each other over time. Every week a GitHub Actions workflow pulls the official [LMArena](https://lmarena.ai) leaderboard dataset, appends any new snapshots to a CSV history, redraws the trend charts, and refreshes the tables below.

Two questions it answers at a glance:

- **Who is winning the frontier race?** The best-rated model from each of the top labs, tracked week by week.
- **How close is open-weight to proprietary?** The best open-weight model against the best proprietary model, and the size of the gap between them.

## Latest standings

<!-- LEADERBOARD_START -->
_Tracked history: Text: 180 snapshots · WebDev: 121 snapshots · Vision: 120 snapshots_

### Text Arena

Leaderboard published 2026-12-18 · change vs 2026-11-22.

| # | Δ | Model | Lab | License | Rating | 95% CI | Votes |
|--:|:-:|-------|-----|---------|-------:|:------:|------:|
| 1 | 🆕 | `GPT-6.3 Astra (Max)` | openai | Proprietary | 1545 | 1534–1556 | 4,143 |
| 2 | ▼1 | `Gemini 4 Carbon (High)` | google | Proprietary | 1537 | 1531–1544 | 12,069 |
| 3 | ▼1 | `Gemini 4 Argon (High)` | google | Proprietary | 1531 | 1526–1535 | 44,564 |
| 4 | 🆕 | `Gemini 4 Neon (xHigh)` | google | Proprietary | 1524 | 1517–1530 | 13,829 |
| 5 | ▼1 | `Claude Opus 5.5 (High)` | anthropic | Proprietary | 1511 | 1506–1516 | 24,236 |
| 6 | ▼1 | `Claude Fable 5.1 (Max)` | anthropic | Proprietary | 1511 | 1506–1516 | 27,156 |
| 7 | ▼1 | `Claude Opus 5 (Max)` | anthropic | Proprietary | 1506 | 1502–1511 | 35,311 |
| 8 | 🆕 | `Gemini 4 Hydrogen (xHigh)` | google | Proprietary | 1506 | 1500–1512 | 12,936 |
| 9 | ▼2 | `Muse Wonder (Max)` | meta | Proprietary | 1505 | 1500–1510 | 24,740 |
| 10 | 🆕 | `Gemini Helium (xHigh)` | google | Proprietary | 1503 | 1493–1512 | 5,582 |

Best open-weight model: `MiMo-V2.6-Pro` (xiaomi, MIT) at #16 with 1492.

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/text-frontier-dark.png"><img alt="Text Arena frontier race chart" src="charts/text-frontier.png"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/text-open-vs-proprietary-dark.png"><img alt="Text Arena open-weight vs proprietary chart" src="charts/text-open-vs-proprietary.png"></picture>

### WebDev Arena

Leaderboard published 2026-12-18 · change vs 2026-12-10.

| # | Δ | Model | Lab | License | Rating | 95% CI | Votes |
|--:|:-:|-------|-----|---------|-------:|:------:|------:|
| 1 | 🆕 | `GPT-6.3 Astra (Max)` | openai | Proprietary | 1942 | 1923–1962 | 1,875 |
| 2 | ▼1 | `Claude Opus 5.5 (Max)` | anthropic | Proprietary | 1819 | 1809–1828 | 6,453 |
| 3 | ▼1 | `Claude Fable 5.2 (xHigh)` | anthropic | Proprietary | 1818 | 1805–1830 | 3,433 |
| 4 | ▼1 | `GPT-6.2 Astra (Max)` | openai | Proprietary | 1777 | 1766–1788 | 4,273 |
| 5 | ▼1 | `Claude Sonnet 5.5 (xHigh)` | anthropic | Proprietary | 1771 | 1763–1779 | 8,650 |
| 6 | ▼1 | `GPT-6 Astra (Max)` | openai | Proprietary | 1766 | 1759–1774 | 11,196 |
| 7 | ▼1 | `Gemini 4 Neon (xHigh)` | google | Proprietary | 1759 | 1749–1769 | 4,846 |
| 8 | ▼1 | `Gemini 4 Carbon (High)` | google | Proprietary | 1757 | 1747–1767 | 5,014 |
| 9 | 🆕 | `Gemini Helium (xHigh)` | google | Proprietary | 1755 | 1741–1769 | 3,062 |
| 10 | ▼2 | `GPT-6.2 Sol (Max)` | openai | Proprietary | 1755 | 1744–1766 | 4,300 |

Best open-weight model: `DeepSeek-V4.1-Flash-20261214 (Max)` (deepseek, MIT) at #18 with 1710.

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/webdev-frontier-dark.png"><img alt="WebDev Arena frontier race chart" src="charts/webdev-frontier.png"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/webdev-open-vs-proprietary-dark.png"><img alt="WebDev Arena open-weight vs proprietary chart" src="charts/webdev-open-vs-proprietary.png"></picture>

### Vision Arena

Leaderboard published 2026-11-25 · change vs 2026-11-09.

| # | Δ | Model | Lab | License | Rating | 95% CI | Votes |
|--:|:-:|-------|-----|---------|-------:|:------:|------:|
| 1 | = | `Claude Fable 5 (High)` | anthropic | Proprietary | 1326 | 1319–1332 | 15,428 |
| 2 | ▲1 | `Claude Fable 5.1 (Max)` | anthropic | Proprietary | 1321 | 1313–1329 | 7,598 |
| 3 | ▼1 | `Claude Opus 5.5 (High)` | anthropic | Proprietary | 1321 | 1312–1330 | 6,457 |
| 4 | = | `Claude Opus 4.7` | anthropic | Proprietary | 1318 | 1311–1324 | 25,450 |
| 5 | = | `Claude Opus 5 (High)` | anthropic | Proprietary | 1317 | 1311–1323 | 19,202 |
| 6 | = | `Gemini 3.8 Flash (High)` | google | Proprietary | 1316 | 1308–1323 | 10,812 |
| 7 | = | `Claude Opus 4.6 (High)` | anthropic | Proprietary | 1315 | 1309–1321 | 22,041 |
| 8 | ▲1 | `Gemini 3.7 Flash (High)` | google | Proprietary | 1314 | 1305–1322 | 6,769 |
| 9 | ▼1 | `Claude Opus 4.7 (High)` | anthropic | Proprietary | 1314 | 1307–1320 | 22,504 |
| 10 | = | `Claude Opus 4.6` | anthropic | Proprietary | 1312 | 1306–1318 | 26,527 |

Best open-weight model: `GLM-5.3-Flash` (zai, MIT) at #22 with 1296.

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
