<h1 align="center">
  <br>
  <a href="https://www.bu.edu/spark/" target="_blank"><img src="https://www.bu.edu/spark/files/2023/08/logo.png" alt="BUSpark" width="200"></a>
  <br>
  Prosecutor Explorer
  <br>
</h1>

<h4 align="center">Ten Massachusetts DA data extracts turned into one comparable set of answers to eight questions about prosecution, plus a grounded Norfolk County chatbot, for the Massachusetts Prosecutor Data Project (MPDP).</h4>

<p align="center">
  <a href="#project-description">Project Description</a> •
  <a href="#repository-structure">Repository Structure</a> •
  <a href="#outputs">Outputs</a> •
  <a href="#how-to-use">How To Use</a> •
  <a href="#data-locations">Data Locations</a> •
  <a href="#handoff-notes">Handoff Notes</a>
</p>

## Project Description

Massachusetts has 11 DA districts. Each releases case and charge records under public-records requests, but every office exports them in its own format, with its own codes, missing fields and errors. A number computed naively from two of these files can look comparable and mean two different things.

Goals for Fall 2026 (DS 701, BU Spark!):

1. **Honest data audit:** check what each extract contains, document every county quirk, and flag where processed numbers do not hold up.
2. **Standardized analysis:** answer the same eight questions in every county with one set of definitions and one chart style.
3. **Working chatbot:** a prototype grounded in verified summary tables, with sources and refusals.
4. **Evaluation framework:** a test set of questions with expected answers that future teams can rerun.

**Client:** Massachusetts Prosecutor Data Project (Nasser Eledroos)
**Spark! PM / TPM:** Sophie Shan / Jihyeon Yun
**Team:** Parin Shaik, Ahthitkitt Pasahahnunwut, Advika Udumula, Peiching Kan, Pavan Kumar Reddy Balpunuri

### The eight shared questions (cases filed 2017 to 2024)

| # | Topic | Question |
|---|---|---|
| Q1 | Volume and trend | How many cases were filed each year, and how has that changed since 2017? |
| Q2 | Per-capita rate | How many cases are filed per 10,000 residents? |
| Q3 | Case outcomes | What share end in dismissal, diversion, plea, trial conviction or acquittal? |
| Q4 | Sentencing | What share of convictions lead to incarceration, probation or fines? |
| Q5 | Pretrial and bail | What share are held pretrial, and how often is cash bail set? |
| Q6 | Time to disposition | What is the median time from filing to disposition, by case type? |
| Q7 | Disparities | Do dismissal and incarceration rates differ by race and sex? |
| Q8 | With controls | Do racial gaps remain within the same offense and prior record? |

Agreed definitions (full detail in `fa26/county_analysis_template.ipynb` and the final report): one case = one docket per defendant; most serious charge decides offense, court, race and sex; case outcome = most severe outcome across charges; minor motor-vehicle offenses excluded (OUI kept); fields more than 20% missing are reported as insufficient data; cells under 30 cases are suppressed; prior record = same person's cases in the 3 years before.

Norfolk answered six client questions specific to that county (2017 to 2025) instead of the shared eight, and those results feed the chatbot. No extract was available for Bristol County.

## Repository Structure

```
.
├── dataset-documentation/           # DATASETDOC-fa26.md (Spark dataset doc) + DATA_DICTIONARY.md (field definitions)
└── fa26/
    ├── county_analysis_template.ipynb   # start here for any new county: section order + Q1-Q8 skeleton
    ├── county_charts.py                 # one metric/plot function per question, prior record, small-cell suppression
    ├── viz_style.py                     # outcome buckets, severity order, colors, plotting helpers
    ├── requirements.txt
    ├── analysis/           # shared loaders for Berkshire and Cape & Islands, annual population CSV
    ├── worcester/          # Worcester: raw EDA, raw cross-check, Q1-Q8
    ├── plymouth/           # Plymouth: EDA, raw cross-check, Q1-Q8
    ├── middlesex/          # Middlesex: EDA, Q1-Q8
    ├── suffolk/            # Suffolk: Q1-Q8
    ├── northwestern/       # Northwestern District (Hampshire + Franklin + Athol): Q1-Q8
    ├── essex_hampden_eda/  # Essex and Hampden: Q1-Q8 notebooks + EDA scripts
    ├── berkshire/          # Berkshire: Q1-Q8
    ├── cape_and_islands/   # Cape & Islands: Q1-Q8
    ├── norfolk_eda/        # Norfolk six client questions, analysis script, HTML dashboard
    ├── norfolk_chatbot/    # Streamlit chatbot + TEST_QUESTIONS.md
    └── data/               # local data folder (gitignored)
```

Each county notebook follows the same pipeline: clean the raw extract (every fix shown with evidence in a "look" cell and checked in a "fix and check" cell), map its codes onto shared categories, build the standard case table, then draw every chart with the shared functions.

## Outputs

* **Final report:** in the [Spark! Drive folder](https://drive.google.com/drive/folders/1PbNgwtEykh0Kj_AcsX2J_GUFHoskQRGi). It has results for every question, what each county could answer, and recommendations.
* **Norfolk chatbot (live, password protected):** https://norfolk-chatbot.streamlit.app
* **Chatbot test set:** `fa26/norfolk_chatbot/TEST_QUESTIONS.md`, 17 questions (10 to answer, 7 to decline) with ground-truth answers
* **County notebooks:** one executed notebook per county (see structure above)
* **Figures:** each notebook writes charts to `figures/<county>/` at 300 DPI. Figures are not tracked in git; they are stored in the [Spark! Drive folder](https://drive.google.com/drive/folders/1PbNgwtEykh0Kj_AcsX2J_GUFHoskQRGi).
* **Final presentation / poster:** in the [Spark! Drive folder](https://drive.google.com/drive/folders/1PbNgwtEykh0Kj_AcsX2J_GUFHoskQRGi)

## How To Use

```bash
git clone https://github.com/BU-Spark/ds-prosecutor-explorer.git
cd ds-prosecutor-explorer
git checkout dev
python3 -m venv .venv && source .venv/bin/activate
pip install -r fa26/requirements.txt openpyxl pyarrow
jupyter lab
```

1. Get the raw data from the Spark! Drive folder and put it where the county notebook's data path cell points (`DATA_DIR`, `BASE`, or `PROSECUTOR_DATA_ROOT` for Berkshire / Cape & Islands).
2. Launch Jupyter from anywhere inside the repo. Notebooks find the repo root with git, then import `viz_style.py` and `county_charts.py` from `fa26/`. Figures save to `fa26/figures/<county>/`.
3. Run all cells. Q2 downloads Census population and needs internet.

Chatbot: see `fa26/norfolk_chatbot/README.md`. It needs an `OPENROUTER_API_KEY` in `.env` or Streamlit secrets, and runs in offline mode without one.

## Data Locations

Raw DA extracts and the client's processed files are **not** in this repo (blocked by `.gitignore`), with one exception: Middlesex raw and cleaned CSVs are in `fa26/data/middlesex/`. Everything else lives in the Spark! Google Drive project folder: https://drive.google.com/drive/folders/1PbNgwtEykh0Kj_AcsX2J_GUFHoskQRGi

See [`dataset-documentation/DATASETDOC-fa26.md`](dataset-documentation/DATASETDOC-fa26.md) for every dataset, its source and known issues, and [`dataset-documentation/DATA_DICTIONARY.md`](dataset-documentation/DATA_DICTIONARY.md) for field definitions, outcome buckets and each county's column mapping.

The records are about real people. Notebooks print no names, judge names or ID numbers, and the chatbot sees only aggregate tables. Keep it that way.

## Handoff Notes

### What we did
* Audited ten DA extracts (Worcester, Plymouth, Middlesex, Essex, Hampden, Berkshire, Cape & Islands, Northwestern, Suffolk, Norfolk) and documented every quirk: swapped date columns, duplicate export rows, truncated labels, undefined codes, missing fields.
* Moved from the client's processed files to raw DA extracts where they existed, and cross-checked the processed files that were kept (Worcester, Plymouth) against raw.
* Agreed on shared definitions with the client and encoded them in `fa26/county_analysis_template.ipynb`, `fa26/county_charts.py` and `fa26/viz_style.py`.
* Completed Q1-Q8 notebooks for nine counties (about 700,900 cases filed 2017-2024). Only Worcester could answer all eight questions.
* Answered Norfolk's six client questions (93,295 cases, 2017-2025) with an HTML dashboard.
* Built and deployed the Norfolk chatbot: Claude Haiku via OpenRouter with tool calls over 12 verified summary charts. It must look up a number before stating it, and it declines what the data can't support.

### Known gaps
* **Not fully comparable across counties:** start dates differ (filing, arraignment, first event, initiation, case-ID year), and Berkshire and Cape & Islands do not apply the motor-vehicle exclusion.
* **Q2 not run** for Worcester, Plymouth, Essex and Hampden. The code is there, but the population figures aren't.
* **Plea vs. trial** is not recorded in Northwestern, Essex and Berkshire, so trial convictions are undercounted there.
* **Sentence data** is insufficient in Suffolk, Plymouth, Hampden, Cape & Islands and Berkshire (Q4).
* **Bail data** is missing or unusable in Plymouth, Middlesex, Norfolk (request denied) and Suffolk (2022 onward only).
* **Q8** can't be measured in Hampden (no person ID) and is supplementary only in Plymouth, Berkshire and Cape & Islands.
* **2023-2024** outcomes and times are provisional because slow cases are still open.
* **Chatbot** covers Norfolk only, and the test set has no recorded automated pass rate.

### Suggested next tasks
1. **Fill Q2 everywhere:** add population for Worcester, Plymouth, Essex and Hampden from the same Census PEP files (vintage 2019 for 2017-2019, vintage 2024 for 2020-2024), stored in one shared population table.
2. **One motor-vehicle rule:** rerun Berkshire and Cape & Islands with the shared exclusion so Q1 and Q2 compare like for like.
3. **Package the shared code:** turn `fa26/viz_style.py` and `fa26/county_charts.py` into a small package with unit tests for the outcome mapping, the case-level rule and the prior-record function.
4. **Cross-county table:** build one table (county x year x metric, with coverage) as the source for a statewide dashboard.
5. **Extend the chatbot:** feed it every county's standardized tables, automatically fact-check each number in an answer against its source table, and record the test-set pass rate on every change.
6. **Support the client's data requests:** plea/trial flag, structured sentences, bail with posting status, true filing dates, stable person IDs, codebooks, raw Suffolk 2017-2024, and a Bristol extract. The final report lists which counties each one unlocks.

### Where to start
1. Read the final report's Methodology and "What each county could answer" table. Then read `fa26/county_analysis_template.ipynb` top to bottom; together they cover every rule the team agreed on.
2. Skim `dataset-documentation/DATA_DICTIONARY.md` to see how each county's raw columns map onto the shared names.
3. Open one finished county next to the template. Northwestern and Suffolk are the clearest: every cleaning step has a "look" cell and a "fix and check" cell.
4. Get Drive access from the PM, pull the data, and rerun one county end to end before changing anything.
5. For the chatbot, start with `fa26/norfolk_chatbot/README.md`, then run `TEST_QUESTIONS.md` against it to get a baseline pass rate.
