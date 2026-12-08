# Fall 2026 work

All Fall 2026 code lives here, one folder per county plus the Norfolk chatbot. The project overview, repo map, setup steps, data locations and handoff notes are in the [top-level README](../README.md).

| Folder | Contents |
|---|---|
| `worcester/` | `worcester_analysis.ipynb` (Q1-Q8), raw EDA and raw-vs-processed cross-check |
| `plymouth/` | `plymouth_analysis.ipynb` (Q1-Q8), EDA and raw-vs-processed cross-check |
| `middlesex/` | `eda_middlesex_2017_2024.ipynb` (EDA), `questions.ipynb` (Q1-Q8) |
| `suffolk/` | `suffolk_analysis.ipynb`: Part A cleaning, Part B Q1-Q8 |
| `northwestern/` | `northwestern_analysis.ipynb`: Part A cleaning, Part B Q1-Q8 |
| `essex_hampden_eda/` | `essex_analysis.ipynb`, `hampden_analysis.ipynb` (Q1-Q8) + EDA scripts |
| `norfolk_eda/` | Norfolk six client questions + HTML dashboard |
| `norfolk_chatbot/` | Streamlit chatbot and `TEST_QUESTIONS.md` |

Install: `pip install -r fa26/requirements.txt`. Set `PROSECUTOR_DATA_ROOT` to the folder of county data downloaded from the Spark! Drive (ask the PM for access).
