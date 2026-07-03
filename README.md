# Queen's Gambit Redux — Female Chess Analytics

An analysis of the careers, federations, and online activity of female chess players, built from the **FIDE rating database** (Feb 2015 – Nov 2024) and **chess.com online games** for 12 tracked women's masters and grandmasters.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Findings at a Glance](#key-findings-at-a-glance)
3. [Analysis Workflow](#analysis-workflow)
4. [Datasets](#datasets)
5. [Repository Structure](#repository-structure)
6. [Tech Stack](#tech-stack)
7. [How to Reproduce](#how-to-reproduce)
8. [Detailed Results](#detailed-results)
9. [Data Sources and References](#data-sources-and-references)
10. [License](#license)

---

## Overview

Women's chess is a small, unevenly distributed population inside a much larger competitive ecosystem, and most of its structure — who earns titles, at what age, in which federations, and how playing patterns online compare to over-the-board results — is buried in millions of monthly rating records. This project treats that structure as the question and works through it in twelve queries, grouped into three parts:

| Part | Focus | Queries |
|---|---|---|
| **I — Player Progression** | Title acquisition, age at title, rating trajectories, and early-career growth. | 1–4 |
| **II — Federation Analysis** | Representation, growth rates, mobility flows, and title patterns across federations. | 5–8 |
| **III — Online Activity & Performance** | Ranking online activity, age vs online games, and Elo-expected vs actual performance on chess.com. | 9–12 |

Each query is self-contained: it starts with a **query plan** written in relational-algebra terms (σ, π, ⨝, γ), then implements it in pandas / numpy, and closes with a short **interpretation of the results**.

Three hypotheses are formally tested:

| Hypothesis | Statement | Result |
|---|---|---|
| **H1** | The younger a WGM is at title, the faster her early-career rating growth. | Weak effect; not statistically significant |
| **H2** | Federations with more titles per year have younger title recipients. | Not statistically significant |
| **H3** | Younger players (below median age) play more online games than older players. | Trend visible (8.5k vs 4.6k games) but *p* ≈ 0.44 — not significant with n = 12 |

---

## Key Findings at a Glance

| # | Question | Headline Result | Metric |
|---|---|---|---|
| 1 | Who earns a Master title, and when? | The youngest observed WGM entry is **age 10**; the oldest, **into her 60s**. Median age at title varies widely by federation. | 105 inferable WGM transition events |
| 2 | Where are women in chess? | Federation representation is heavily skewed toward the top-15, and mobility is rare — only **1.4% of female players** ever change federation. | 929 federation-switch events across ~66.5k players |
| 3 | Do online players outperform their FIDE Elo? | Several tracked players consistently exceed their Elo-expected score online, hinting at behavioural differences between online and OTB play. | Elo-expected vs actual score computed per player |
| 4 | Do younger players play more online? | Younger < 33 played **~8,470** games on average; older ≥ 33 played **~4,561**. Direction expected but *p* ≈ 0.44 with only 12 mapped players. | Two-sample t-test |

---

## Analysis Workflow

```mermaid
flowchart LR
    A["FIDE ratings CSV<br/>4.8M player-month rows"] --> B["Load and audit<br/>dtype + integrity checks"]
    C["chess.com games CSV<br/>304,767 online games"] --> D["Load, normalise usernames,<br/>parse game dates"]
    M["Player mappings CSV<br/>12 chess.com <-> FIDE IDs"] --> D

    B --> P1["Part I<br/>Title events + age at title<br/>Rating trajectories<br/>Growth H1 (Welch t-test)"]
    B --> P2["Part II<br/>Federation counts + growth<br/>Mobility + net inflow<br/>Titles vs age H2 (Pearson)"]

    B --> J["Join chess.com games<br/>with FIDE ratings<br/>(temporal, strictly-prior)"]
    D --> J
    J --> P3["Part III<br/>Online activity ranking<br/>Elo expected vs actual<br/>Activity by age H3 (t-test)"]

    P1 --> R["Findings"]
    P2 --> R
    P3 --> R
```

Every downstream analysis re-derives from the two loaded CSVs plus the mapping — there is no hidden intermediate cache — so the notebook is fully reproducible top-to-bottom.

---

## Datasets

### 1. FIDE ratings — `data/fide_ratings.csv.gz` (~19 MB gzipped)

Monthly FIDE rating records for chess players from **February 2015 through November 2024**. Each row is a single *player-month* observation; `(ID, DATE)` is the unique key. Approximately **4.8 million rows**.

| Column | Description |
|---|---|
| `ID` | Unique FIDE player identifier |
| `NAME` | Player name |
| `SEX` | `F` (female) / `M` (male) |
| `BORN` | Year of birth |
| `FED` | Federation code (3-letter) |
| `FLAG` | Activity status (`W` active, `WI` inactive) |
| `DATE` | Rating list month (`YYYY-MM`) |
| `TITLE` | FIDE title, if any (`WFM`, `WIM`, `WGM`, `FM`, `IM`, `GM`, ...) |
| `SRTNG` | Standard rating |
| `RRTNG` | Rapid rating |
| `BRTNG` | Blitz rating |
| `SGM` / `RGM` / `BGM` | Games played that period in Standard / Rapid / Blitz |

### 2. chess.com online games — `data/chess_com_games.csv.gz` (~6 MB gzipped)

**304,767 online games** for the tracked group of 12 female players, one row per game.

| Column | Description |
|---|---|
| `game_id` | chess.com game identifier |
| `end_time` | Timestamp when the game ended (parsed to `game_date`) |
| `rated` | Whether the game affected online rating |
| `time_class` | Time control class (`bullet`, `blitz`, `rapid`, `daily`) |
| `wgm_username` | Anchor username for the tracked player in the game |
| `white_username`, `white_rating`, `white_result` | White side identity, online rating, result |
| `black_username`, `black_rating`, `black_result` | Black side |

### 3. Player mappings — `data/player_mappings.csv` (12 rows)

Bridge from chess.com usernames to FIDE `ID` for the tracked women's players.

| Column | Description |
|---|---|
| `id` | Local index |
| `username` | chess.com handle |
| `fid` | FIDE player ID |
| `name` | Player name |

---

## Repository Structure

```
Queens-Gambit-Female-Chess-Analytics/
├── README.md
├── LICENSE
├── pyproject.toml            # uv-friendly project metadata + deps
├── requirements.txt          # pip-friendly mirror of dependencies
├── .python-version           # 3.12
├── .gitignore
├── data/
│   ├── fide_ratings.csv.gz
│   ├── chess_com_games.csv.gz
│   └── player_mappings.csv
└── notebooks/
    └── queens_gambit_analysis.ipynb
```

---

## Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Panel data loading, reshaping, joins, group-bys |
| `numpy` | Numerical operations underlying the above |
| `scipy` | `stats.ttest_ind` (Welch t-test), `stats.pearsonr`, `stats.linregress` |
| `matplotlib` | All charts |
| `jupyter` | Notebook environment |

Pandas reads gzipped CSVs natively, so no separate decompression step is required.

---

## How to Reproduce

### Option A — with `uv` (recommended, matches the project's `pyproject.toml`)

```bash
git clone https://github.com/DataScienceVishal/Queens-Gambit-Female-Chess-Analytics.git
cd Queens-Gambit-Female-Chess-Analytics

uv sync                                # creates .venv and installs pinned deps
uv run jupyter lab notebooks/queens_gambit_analysis.ipynb
```

### Option B — with plain `pip`

```bash
git clone https://github.com/DataScienceVishal/Queens-Gambit-Female-Chess-Analytics.git
cd Queens-Gambit-Female-Chess-Analytics

python3 -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab notebooks/queens_gambit_analysis.ipynb
```

The notebook reads all three data files via relative paths (`../data/...`), so it works out of the box without editing.

---

## Detailed Results

### Part I — Player Progression

- **Query 1** — Filtered the FIDE panel to female players only: **~4.79 million female-month observations across 66,556 unique players**.
- **Query 2** — Detected the first observed transition into a Master-level title (`WFM`, `WIM`, `WGM`, `FM`, `IM`, `GM`). Only *inferable* transitions were kept — a player must appear in the panel *before* the title with a non-Master title, so we know the change was observed rather than assumed. **105 inferable WGM events** in total.
- **Query 3** — Tracked the rating trajectory (Standard, Rapid, Blitz) of the youngest and oldest inferable WGM recipients across 2016–2024.
- **Query 4 (H1)** — Split WGM earners by median age at title and compared 3-year post-title Standard rating growth with a one-sided Welch t-test. The younger group's mean growth was higher, but the effect was **not statistically significant** at α = 0.05.

### Part II — Federation Analysis

- **Query 5** — Female player counts per federation, using each player's most recent record. The top-15 federations dominate; the long tail of 100+ federations each represents fewer than 100 players.
- **Query 6** — Average annual growth rate in the female population per federation between 2015 and 2024. Growth is uneven: some federations post double-digit growth, others contract.
- **Query 7** — Federation mobility: **929 players (1.40%)** changed federation at least once. Net inflow was computed per federation, surfacing a small set of "talent magnets" and a corresponding set of net exporters.
- **Query 8 (H2)** — Pearson correlation between titles-awarded-per-year and mean age at title, per federation, restricted to federations with ≥ 5 titles. Correlation is weak; **H2 not supported**.

### Part III — Online Activity & Performance

- **Query 9** — Ranked the 12 mapped Masters/Grandmasters by total online games played.
- **Query 10** — Pearson correlation between age and online games played across the tracked group: **r ≈ −0.256, p ≈ 0.423** — direction expected, not significant.
- **Query 11** — Attached each online game's closest strictly-prior FIDE Standard rating to compute Elo-expected scores, then compared to actual results. Several players consistently outperform their Elo expectation online.
- **Query 12 (H3)** — Two-sample t-test on games played by age group (median age = 33). Younger: **~8,470** games; older: **~4,561**; *p* ≈ 0.44. **H3 not supported**, though sample size (n = 12) limits statistical power.

---

## Data Sources and References

- **FIDE Rating Lists** — International Chess Federation monthly rating lists. <https://ratings.fide.com/>
- **chess.com Public Data API** — <https://www.chess.com/news/view/published-data-api>
- Elo, A. E. (1978). *The Rating of Chess Players, Past and Present*. New York: Arco.
- Glickman, M. E. and Jones, A. C. (1999). 'Rating the chess rating system'. *Chance*, 12(2), 21–28.

---

## License

Released under the [MIT License](LICENSE). The underlying FIDE and chess.com data is redistributed for research and educational use under the terms of the respective providers.
