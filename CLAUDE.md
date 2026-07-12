# Steam Review Discrepancy Analysis

## Project Goal

Portfolio data analytics project (replacing a weaker decision-tree project) to demonstrate EDA, data cleaning, and insight generation skills — distinct from the existing ML/deep-learning and app-dev projects.

**Core question:** Does the gap between critic reception and player reception on Steam predict commercial performance (estimated owners)? Secondary questions: does this relationship vary by genre or release era?

This was chosen over a straight "profitability" analysis because development cost data isn't available in any accessible dataset, and over a "player retention" angle because that requires time-series player-count data (e.g. SteamCharts-style historical concurrent players) that this dataset doesn't have — a single static snapshot can't show a trajectory.

## Dataset

**Source:** FronkonGames Steam Games Dataset (Kaggle), scraped via Steam's Store API + SteamSpy.
**Location:** `~/workspace/projects/steamAnalysis/`
**Files:** `games.csv` (in use), `games.json` (not needed — same data, just nested lists instead of comma-joined strings; CSV has everything required as flat scalar columns), `archive.zip` (original download).

**Size:** ~125,855 games. Most are small/unreviewed indie, playtest, and asset-flip titles — this matters for later filtering.

### Known issue: fixed

The original CSV header was malformed: `Discount` and `DLC count` were merged into a single header token (`DiscountDLC count`), missing a comma. Since CSV columns align positionally, every header label from that point rightward described the *next* column's actual data (e.g. `About the game` was showing small integers that belonged one column over; `Positive` showed all-zero because the real `Positive` values had shifted into what displayed as `Negative`, etc.).

**Fix applied:**
```bash
cp games.csv games.csv.bak
sed -i '1s/DiscountDLC count/Discount,DLC count/' games.csv
```
Verified against a known title (`Fantasy General II`, Metacritic score 80) — confirmed the corrected columns now match the real Steam page. `games.csv.bak` retained as an unmodified backup.

## Column Plan

**Using:**
| Column | Role | Notes |
|---|---|---|
| `Metacritic score` | Critic signal | Numeric 0–100, already clean, no scraping needed |
| `Positive` / `Negative` | User signal | Steam review counts via SteamSpy; compute positivity ratio as `Positive / (Positive + Negative)` |
| `Estimated owners` | Sales proxy | Currently a string range (e.g. `"0 - 20000"`) — needs parsing into a numeric midpoint or ordinal bucket |
| `Price`, `Release date`, `Genres`, `Developers`, `Publishers` | Supporting/segmentation fields | |
| `AppID`, `Name` | Identifiers | |

**Dropping:**
- `User score` — dead field, always 0 across the entire dataset. Known limitation: Valve's Store API stopped populating this legacy field years ago, so every scraped Steam dataset shows it as 0 regardless of source.
- `Recommendations` — Steam's own combined review total (positive + negative undifferentiated), separate from SteamSpy's `Positive`/`Negative` split. Same underlying user action (the thumbs up/down click), two different aggregations of it. Redundant with `Positive + Negative` for volume purposes. Keep only as a **diagnostic flag**: if `Recommendations > 0` but `Positive` and `Negative` are both 0, that row's SteamSpy review split is broken/missing — not a genuine zero-review game — and should be excluded from sentiment analysis rather than treated as a true zero.
- `Metacritic url` — not needed; the score is already a clean column, no scraping required.

## Known Scoping Constraint

Only a small fraction of the ~125K games have ever been reviewed by Metacritic — critic coverage skews heavily toward notable/bigger releases. The critic-vs-user comparison will necessarily run on that filtered subset (likely a few thousand titles), not the full catalog. This needs to be stated explicitly in the final write-up so the findings don't read as a full-market claim.

## Remaining Steps

1. **Row-level integrity check** — confirm the header fix didn't mask a deeper issue. Check field-count consistency per row with Python's `csv` module (respects quoting) to rule out embedded-comma corruption in free-text fields like `About the game`. The header bug was uniform across every row checked so far, which points to header-only corruption, but this hasn't been verified across the full 125K rows yet.
2. **Clean and slim the dataset** — select the columns listed above into a working table; parse `Estimated owners` into a numeric value; filter to `Metacritic score > 0` for the critic-comparison subset (keep the full unfiltered table separately for anything Steam-side-only, e.g. general catalog stats).
3. **EDA** — distributions of critic score, user positivity ratio, and the gap between them (`Metacritic score` normalized to 0–1 vs. `Positive/(Positive+Negative)`); identify outliers and messy rows.
4. **Core analysis** — correlation between critic/user gap and `Estimated owners`; check whether the relationship holds/varies across genre and release era (e.g. pre- vs. post-2015).
5. **Visualizations** — 3–5 polished charts (Seaborn/Plotly preferred over default Matplotlib).
6. **Write-up** — short (3–4 sentence) plain-language conclusion stating what the findings actually mean, including the scoping caveat above.
7. **Ship** — Jupyter notebook + clean README on GitHub, matching the format of the existing portfolio projects.

## Environment Notes

- OS: Pop!_OS (System76), GNU `sed`/coreutils — no BSD/macOS syntax differences to worry about.
- Working directory: `~/workspace/projects/steamAnalysis/`
