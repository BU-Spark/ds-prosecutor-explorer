# Northwestern District: prosecution analysis (2017-2024)

Owner: Advika

Northwestern District = Hampshire County + Franklin County + the town of Athol (Worcester County).

## What is in this folder

| File | What it does |
|---|---|
| `northwestern_analysis.ipynb` | The whole analysis. **Part A** looks at the raw files and fixes each problem (look, then fix, then check). **Part B** follows the team template (`county_analysis_template.ipynb`) and answers Q1-Q8 with the shared `viz_style.py` and `county_charts.py`. |

Charts are saved to `figures/northwestern/` at the repo root (300 DPI, same file names as the other counties).

## Data needed (not in GitHub)

Raw data is never committed (`.gitignore` blocks `.xlsx` and `.parquet`). Put these files in one folder on your computer and set `DATA_DIR` in the "Load Data" cell:

| File | Used for |
|---|---|
| `Northwestern FILED.xlsx` | everything (after cleaning) |
| `Northwestern DISPOSED.xlsx` | checking the date swap, and older history for prior record |
| `Northwestern BAIL.xlsx` | Q5 bail |
| `charges-filed-northwestern.parquet` (client's processed file) | only as a lookup table: charge code -> offense category |

File names can use spaces or `_`; the notebook finds them by name.

## How to run

1. Open the repo folder in VS Code or Jupyter (the notebook must sit inside the repo, so it can find `viz_style.py` and `county_charts.py`).
2. `pip install -r fa26/requirements.txt openpyxl pyarrow` (openpyxl reads Excel, pyarrow reads parquet).
3. Set `DATA_DIR` in the "Load Data" cell.
4. Run all cells (about 2 minutes; reading the Excel files is the slow part).
5. Q2 downloads Census population from census.gov, so it needs internet.

## Cleaning decisions (Part A)

Every row below has a "look" cell that shows the problem before it is fixed.

| # | Problem | Evidence in the notebook | Fix |
|---|---|---|---|
| 1 | Column names end with ":", a few values have extra spaces | prints names and counts | strip; drop private columns (judge, police report no., comments) |
| 2 | About 10,000 extra rows (one row per court fee) | rows per charge; which columns change | one row per charge (case + defendant + count) |
| 3 | FILED file: `Offense Date` and `Dispo Date` are swapped | FILED vs DISPOSED date match: 0.5% before, 100% after the swap | swap back |
| 4 | A few impossible dates (year 0201, 2036...) | count + examples | set to blank |
| 5 | 228 dockets with more than one person | count | case = docket + defendant (agreed rule) |
| 6 | Over half of charges have class "CONVERSION" | class counts | fill from same charge code / same law (tested: 92% right on known charges) |
| 7 | No offense category | lookup coverage (100%) | client's `offense_group` by charge code; Motor Vehicle excluded, OUI/DUI kept |
| 8 | Race typos; Hispanic in a separate column | race x ethnicity table | one race/ethnicity field |
| 9 | Sex blank | value counts | blank -> Unknown |
| 10 | Open cases have no disposition | status x disposition table | marked Pending (left out of outcomes) |
| 11 | Sentence spread over 4 columns | share filled | joined into one text field for Q4 |

## Outcome mapping (short version)

- **Plea:** G, GF, GLESS, DEL, DLF, NOLO, YO, DYS. Plea and trial are **not** separated in Northwestern (the reason is blank for 80% of guilty charges), so all guilty findings are Plea, the same as Worcester.
- **CWOF:** CWF
- **Diversion:** 276 (pretrial probation), 276A/10 (Valor Act), CVA, FNP
- **Dismissal:** NP, NP/ARR, DRC, DSM, DSM/ARR, DSMP, DSMC, DISC, DISL, CNC, A/S
- **Acquittal:** NG, NGMI, NGI, DV, RFNG, NDL
- **Excluded (civil):** R, RF, NR, CVL
- **Other:** transferred, closed-indicted, incompetent, SDP findings (0.3%)

## Which questions have charts

| Q | Status |
|---|---|
| Q1 Volume | done |
| Q2 Per capita | done (needs internet for Census data). Athol is not in the population. |
| Q3 Outcomes | done (Trial Conviction is empty, see above) |
| Q4 Sentencing | done (6% of convicted cases have no sentence) |
| Q5 Bail | done for **2020-2024 only** (bail file starts in 2019). No "unable to post" chart: posting is not recorded. |
| Q6 Time to disposition | done |
| Q7 Race / sex rates | done, plus incarceration tables |
| Q8 Controls heatmap | done. Prior record for 2017-2019 is undercounted (FILED file starts in 2017). |

## Main results (test run, Nov 2026)

These are lower than the Sprint 1 slides because Motor Vehicle cases are now left out.

- 33,512 cases filed 2017-2024; 30,889 finished cases used for outcomes.
- 2020 was 33% below 2019; 2024 was 13% below 2017.
- Outcomes: Dismissal 41%, Plea 26%, CWOF 23%, Diversion 8%, Acquittal 1%.
- Convicted cases: 42% incarceration, 37% probation, 14% fines/other.
- Bail (2020-2024): 75% released on recognizance, 18% cash bail (median $750), 6% held without bail.
- Median 153 days from filing to disposition; it peaked at 231 days for 2020 cases.

## Questions for the client

See the last section of the notebook.
