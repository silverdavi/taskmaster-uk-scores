# Taskmaster (UK) per-task scoring dataset

A research-friendly dataset of every scored task on **Taskmaster UK** —
**Series 1–20**, **Champion of Champions 1–4**, and **New Year Treats 1–6**
— with the score each contestant received on each individual task.

| | |
|---|---|
| Coverage | Series 1–20, CoC 1–4, NYT 1–6 |
| Tasks | 1,019 |
| Contestants | 130 unique |
| Per-task scored rows | 5,095 |
| Last broadcast covered | New Year Treat 6 (January 2026) |
| Format | CSV, SQLite |
| Licence | [CC BY-SA 4.0](LICENSE) |

## Why this dataset

Other public sources are either incomplete, out of date, or only have per-episode totals:

| Source | Coverage as of May 2026 | Notes |
| --- | --- | --- |
| [`tdlm.fly.dev`](https://tdlm.fly.dev/taskmaster) (Datasette) | up to Series 16 + CoC III | great schema, no Series 17–20 or CoC 4 |
| [`taskmaster.info`](https://taskmaster.info) | full | rendered HTML only, no bulk download |
| [Kaggle "Comedians Challenged"](https://www.kaggle.com/datasets/sujaykapadnis/comedians-challenged-ridiculous-taskmaster-ds) | up to ~Series 15 | static |
| [Channel 4 / `taskmaster.tv` leaderboards](https://taskmaster.tv/leaderboards) | per-series totals only | no per-task data |
| **This dataset** | Series 1–20, CoC 1–4, NYT 1–6 | per-task, tidy CSV + SQLite |

## New Year Treats

- Versions before December 2026 had copies of New Year Treat 6 under New Year Treats
  1–5 ([#1](https://github.com/silverdavi/taskmaster-uk-scores/issues/1)). Those
  now hold the real 2021–2025 specials, as `task_id` 980–1008. IDs 1009–1034 are unused.
- In New Year Treats 1–5, a disqualification is scored 0, and tasks in several parts have
  one row per part (`4a`, `4b`). When a task's parts share one score, it is on the first
  part and the others are blank. In the rest of the dataset a disqualification is blank.
- In New Year Treat 2, Alan Davies stood in for Jonnie Peacock in the studio. The points
  are listed under Jonnie Peacock, as in the show.

## Files

```
data/
├── scores_long.csv   # 5,095 rows: one (task, contestant) per row  ← main file
├── scores_wide.csv   # 1,019 rows: one task per row, contestants in seat columns
├── tasks.csv         # 1,019 rows: task metadata + flags
├── episodes.csv      #   194 rows: per-episode totals as printed in the official tables
├── series.csv        #    30 rows: series / special metadata
└── taskmaster.sqlite # SQLite with tables: series, tasks, scores
```

### `scores_long.csv` — main table

| Column | Type | Description |
| --- | --- | --- |
| `task_id` | int | unique task id, joins to `tasks.task_id` |
| `series` | text | e.g. `Series 20`, `Champion of Champions 4`, `New Year Treat 6` |
| `episode_num` | int | episode number within the series (1 for one-off specials) |
| `episode_title` | text | episode title (Channel 4 broadcast name) |
| `task_num` | text | usually `1`–`5`; `T` for tiebreak rows |
| `is_prize` | 0/1 | true for the opening "Prize task" round |
| `is_live` | 0/1 | true for the studio "Live" round (usually task 5) |
| `is_tiebreak` | 0/1 | true for tiebreaker tasks |
| `contestant` | text | contestant name |
| `score` | float | points awarded (1–5 typical, can be higher with bonuses) |

### `episodes.csv` — official totals

Contains the **official totals as printed in the show's broadcast tables**, in seat
order. These should be treated as authoritative — they include bonus points awarded
during live tasks (e.g. the "lamé duck" task in S20E5) and other ad-hoc adjustments
that aren't always captured as separate rows in the per-task tables. Summing
`scores_long.csv` per episode/contestant will therefore *occasionally* disagree
with the official total by a few points. Affected episodes include S20E2 (Reece +5
bonus), S20E5 (lamé-duck bonuses), and a handful in earlier series. The sums match
exactly for ≈ 95 % of episodes.

## Quick checks

```sh
sqlite3 data/taskmaster.sqlite \
  "SELECT contestant, SUM(score) FROM scores
   WHERE series='Series 20' GROUP BY contestant ORDER BY 2 DESC;"
# Ania Magliano    152
# Maisie Adam      151   ← Series 20 winner (see episodes.csv for tiebreak)
# Phil Ellis       151
# Reece Shearsmith 142   (wiki: 148 — diff = bonus rows in E2/E5)
# Sanjeev Bhaskar  142

sqlite3 data/taskmaster.sqlite \
  "SELECT contestant, SUM(score) FROM scores
   WHERE series='Champion of Champions 4' GROUP BY contestant ORDER BY 2 DESC;"
# Mathew Baynton 20   ← CoC 4 champion
# Maisie Adam    19
# John Robins    16
# Andy Zaltzman  11
# Sam Campbell   10
```

## Loading

```python
import pandas as pd
scores = pd.read_csv("data/scores_long.csv")
print(scores.head())
```

```python
import sqlite3
con = sqlite3.connect("data/taskmaster.sqlite")
df = pd.read_sql("SELECT * FROM scores WHERE series='Series 9'", con)
```

## Source and attribution

Compiled from the [Taskmaster Fandom Wiki](https://taskmaster.fandom.com/) (CC BY-SA 3.0),
cross-checked against [`tdlm.fly.dev`](https://tdlm.fly.dev/taskmaster) for Series 1–16
and the [British Comedy Guide](https://www.comedy.co.uk/tv/taskmaster/episodes/) for New Year Treats 1–5.
The show *Taskmaster* is © Avalon Television. This dataset contains only factual
score data and is not affiliated with or endorsed by the rights holders.

If you use the data in a publication or post, a link back to this repo is appreciated.

## Requests, corrections, ideas

- **Want a new column / field / coverage?** Open a [feature request](https://github.com/silverdavi/taskmaster-uk-scores/issues/new?template=feature_request.yml).
- **Spotted a wrong score or typo?** File a [data correction](https://github.com/silverdavi/taskmaster-uk-scores/issues/new?template=data_correction.yml).
- **General chat / "have you considered…?"** drop into [Discussions](https://github.com/silverdavi/taskmaster-uk-scores/discussions).

## Licence

Released under the [Creative Commons Attribution-ShareAlike 4.0 International
licence](LICENSE) (CC BY-SA 4.0), compatible with the source wiki's CC BY-SA 3.0.
