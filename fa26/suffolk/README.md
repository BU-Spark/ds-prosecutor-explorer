# Suffolk County: prosecution analysis (2017-2024)

Owner: Advika

## What is in this folder

| File | What it does |
|---|---|
| `suffolk_analysis.ipynb` | The whole analysis. **Part A** looks at the data and fixes each problem (look, then fix, then check). **Part B** follows the team template (`county_analysis_template.ipynb`) and answers Q1-Q8 with the shared `viz_style.py` and `county_charts.py`. |

Charts are saved to `figures/suffolk/` at the repo root (300 DPI, same file names as the other counties).

## Data needed (not in GitHub)

Raw data is never committed (`.gitignore` blocks `.xlsx` and `.parquet`). Put these files in one folder and set `DATA_DIR` in the "Load Data" cell:

| File | Used for |
|---|---|
| `Suffolk_Filed.xlsx`, `Suffolk_Disposed_.xlsx` (raw DA files) | Check 1 only: they cover 2025 only |
| `filed-suffolk.parquet` (client's combined file) | all analysis, **original DA columns only** |
| `bail-suffolk.parquet` (optional) | Q5 check only |

**Why the combined file?** The raw Suffolk files only cover 2025. The combined file merges the older DA records requests. We use only the columns that came from the DA, plus the client's `offense_group` label (charge code -> category) so names match the other counties. We do not use the client's own outcome or flag columns. Years 2014-2016 are loaded only so the 3-year prior record is complete for 2017.

## How to run

1. Open the repo folder in VS Code or Jupyter (the notebook must sit inside the repo, so it can find `viz_style.py` and `county_charts.py`).
2. `pip install -r fa26/requirements.txt openpyxl pyarrow` (openpyxl reads Excel, pyarrow reads parquet).
3. Set `DATA_DIR` in the "Load Data" cell.
4. Run all cells (about 1 minute).
5. Q2 downloads Census population from census.gov, so it needs internet.

## Cleaning decisions (Part A)

Every row below has a "look" cell that shows the problem before it is fixed.

| # | Problem | Fix |
|---|---|---|
| 1 | Raw Suffolk files cover 2025 only | use original DA columns from the combined file |
| 2 | Data source changes in 2022 (old WADADAM export through 2021, new records requests after) | flagged in the notes for Q1 and Q3 |
| 3 | Cut-off text ("General Continu", "Verdict - Jury") | replaced with the full spelling (written out in the notebook) |
| 4 | The real result is a reason number (Plea + 2 = CWOF, Plea + 1 = pretrial probation) | decoded with `Dispositions_and_Reasons_Damion_KEY.pdf` |
| 5 | Open / Default cases have no disposition | marked Pending (left out of outcomes) |
| 6 | 23 future dates; 9-15% of charges end before they were filed (typical gap about 2 weeks) | future dates -> blank; negative intervals left out of Q6; asked the client |
| 7 | Race / sex codes with no key; race 13% blank | readable labels; blank -> Unknown |
| 8 | Court is a code in old years and a name in new years; one cut-off name | one court name |
| 9 | Class codes F / M+ / M- / CM plus rare codes | readable class, rare codes -> Unknown |
| 10 | Offense category | `offense_group`; Motor Vehicle excluded, OUI/DUI kept |

## Outcome mapping (short version)

- **Dismissal:** Dismissed, Nole Prosequi, No True Bill
- **Plea:** Plea with a guilty / delinquent reason
- **Trial Conviction / Acquittal:** jury or bench verdict, decided by the reason number
- **CWOF:** Continued w/o Finding, and Plea + "CWF (ASF)"
- **Diversion:** Pre Trial Probation, Diversion, Filed w/o Change of Plea, and Plea + "Pretrial Probation"
- **Pending:** open / default with no disposition, General Continuance
- **Excluded:** Convert to Civil
- **Other:** trial with no reason number, bound over, transferred, closed for statistics (0.1%)

## Which questions have charts

| Q | Status |
|---|---|
| Q1 Volume | done |
| Q2 Per capita | done (needs internet for Census data) |
| Q3 Outcomes | done |
| Q4 Sentencing | **insufficient data**: 99% of convicted charges have no sentence. The cell prints the evidence. |
| Q5 Bail | **insufficient data**: no bail records before 2022, and only about 30% of 2022-2024 cases. The cell prints the evidence. |
| Q6 Time to disposition | done (6.5% of cases left out: disposition before filing) |
| Q7 Race / sex rates | done (no incarceration: no sentence data) |
| Q8 Controls heatmap | done |

## Main results (test run, Nov 2026)

These are lower than the Sprint 1 slides because Motor Vehicle cases are now left out.

- 124,551 cases filed 2017-2024; 106,929 finished cases used for outcomes.
- 2020 was 37% below 2017; 2024 was 2% below 2017.
- Outcomes: Dismissal 68%, Plea 15%, CWOF 10%, Diversion 2%, Acquittal 2%, Trial Conviction 2%.
- Median 223 days from filing to disposition; it peaked at 404 days for 2020 cases.
- Black and Hispanic defendants have a higher dismissal rate than White defendants in most offense x prior-record groups (Q8 heatmap).

## Questions for the client

See the last section of the notebook.
