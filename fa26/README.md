# Fall 2026 work

All Fall 2026 code lives here, one folder per county plus the Norfolk chatbot. The project overview, repo map, setup steps, data locations and handoff notes are in the [top-level README](../README.md).

| Folder | Contents |
|---|---|
| `worcester/` | `worcester_analysis.ipynb` (Q1-Q8), raw EDA and raw-vs-processed cross-check |
| `plymouth/` | `plymouth_analysis.ipynb` (Q1-Q8), EDA and raw-vs-processed cross-check |
| `middlesex/` | `eda_middlesex_2017_2024.ipynb` (EDA), `middlesex_analysis.ipynb` (Q1-Q8 on team template), `questions.ipynb` (earlier Q1-Q8) |
| `suffolk/` | `suffolk_analysis.ipynb`: Part A cleaning, Part B Q1-Q8 |
| `northwestern/` | `northwestern_analysis.ipynb`: Part A cleaning, Part B Q1-Q8 |
| `essex_hampden_eda/` | `essex_analysis.ipynb`, `hampden_analysis.ipynb` (Q1-Q8) + EDA scripts |
| `berkshire/` | `berkshire_analysis.ipynb` (Q1-Q8) |
| `cape_and_islands/` | `cape_and_islands_analysis.ipynb` (Q1-Q8) |
| `analysis/` | Loaders shared by Berkshire and Cape & Islands, plus `annual_population.csv` |
| `norfolk_eda/` | `norfolk_six_shared_questions_2017_2025.ipynb` (final), `norfolk_six_questions.ipynb` (earlier version), `norfolk_analysis.py`, HTML dashboard |
| `norfolk_chatbot/` | Streamlit chatbot and `TEST_QUESTIONS.md` |
| `data/` | Local data folder (gitignored); put the county data from the Spark! Drive here |

Install: `pip install -r fa26/requirements.txt`. Set `PROSECUTOR_DATA_ROOT` to the folder of county data downloaded from the Spark! Drive (ask the PM for access), or put it in `fa26/data/`.