# MTB Training Analytics

Personal mountain biking data from my Garmin FIT exports, processed with Python and SQLite and visualized in Power BI.

![Dashboard screenshot](powerbi/dashboard_screenshot.png)

## Question

How did my MTB volume, climbing pace (VAM), and heart rate change across the 2023–2026 seasons, and how much can those numbers actually say about fitness?

## Results

- From 9,199 raw Garmin FIT files, I parsed 439 activities and kept 215 MTB rides after cleaning (214 rides in 2023–2026, plus one 0.1 km test ride in December 2022 that is filtered out of the dashboard).
- Across 2023–2026 I logged **214 rides**, **7,655 km**, and **158,819 m** of elevation gain (about 650 hours of riding).
- **2025** was my highest-volume season (74 rides, 2,853 km, 53,211 m). Riding peaks in May (42 rides) and stops in winter.
- Time-weighted average VAM (`total_ascent_m / total_hours`) was highest in **2024 at 284 m/h** (average HR: 136 bpm). Between **2025 and 2026**, average VAM increased from **232 to 265 m/h** while average HR dropped from **132 to 124 bpm**.
- Heart rate recording starts in 2024 (I did not use an HR sensor in 2023; overall average HR for 2024–2026 is 130 bpm).
- Because VAM depends heavily on route gradient and terrain selection, these numbers do not prove a fitness gain on their own.

### Data quality fix

While reviewing the dataset, I found that every ride had been loaded twice: on Windows' case-insensitive filesystem, `src/parse_fit.py` matched the same files with both `glob("*.FIT")` and `glob("*.fit")`. I fixed `src/parse_fit.py` to read each file once, added deduplication to `src/clean_data.py`, and rebuilt `data/processed/` and the SQLite database (reducing the 2023–2026 count from 428 duplicated rows to 214 unique rides).

## How to run

Raw FIT files (`data/raw/`) and the full intermediate summary (`data/processed/all_activities_summary.csv`) are gitignored and kept local only. The cleaned MTB dataset (`data/processed/mtb_rides_clean.csv`) and SQLite database (`data/processed/mtb_analytics.db`) are included in the repository.

```bash
pip install -r requirements.txt
python src/parse_fit.py   # only needed if you have raw .fit files in data/raw/fit_files/
python src/clean_data.py  # requires local data/processed/all_activities_summary.csv
python src/load_to_sql.py
```

- **Notebook**: open `notebooks/01_exploration.ipynb`.
- **SQL**: run `sql/analysis_queries.sql` against `data/processed/mtb_analytics.db`.
- **Power BI**: open `powerbi/mtb_dashboard.pbip` in Power BI Desktop.

### Updating the CSV path in Power BI

The semantic model in `powerbi/mtb_dashboard.SemanticModel/definition/tables/mtb_rides_clean.tmdl` currently references a local Windows path:

```text
C:\mtb-training-analytics\data\processed\mtb_rides_clean.csv
```

To refresh the report on another machine, either change the source path in Power BI Desktop (**Transform data -> Data source settings -> Change Source**) or edit the `File.Contents(...)` path in `mtb_rides_clean.tmdl` and click **Refresh**.
