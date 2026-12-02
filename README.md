# Prosecutor Explorer county analyses

| County | Executed analysis | Figures |
| --- | --- | --- |
| Berkshire | [Eight shared questions, 2017–2024](berkshire_analysis.ipynb) | [12 figures](figures/berkshire/) |
| Cape & Islands | [Eight shared questions, 2017–2024](cape_and_islands_analysis.ipynb) | [12 figures](figures/cape_and_islands/) |
| Norfolk | [Six county-specific questions, 2017–2025](norfolk_six_shared_questions_2017_2025.ipynb) | [12 figures in notebook order](figures/norfolk/) |

Berkshire and Cape & Islands cover case volume, population-adjusted rates, outcomes, sentencing, bail, time to disposition, demographic comparisons, and dismissal by offense. Some questions require several figures. Q8 shows an offense-only supplement because prior-record adjustment is unavailable. Cape’s case-ID year is an unverified filing-year proxy. Each notebook explains the coverage limits beside the corresponding result.

[County template](county_analysis_template.ipynb) · [Visualization style](viz_style.py) · [Shared chart functions](county_charts.py) · [County analysis helpers and population data](analysis/)

## Reproduce the figures

Install the Python dependencies with `python -m pip install -r analysis/requirements.txt`. Launch Jupyter from the repository root and run the selected notebook from the first cell. Set `PROSECUTOR_DATA_ROOT` to the directory containing the original `berkshire`, `cape and island`, and `norfolk` data folders. The default is the repository’s parent directory. Each notebook reads its own county’s inputs, writes charts under `figures/`, and writes local tables under `output/`.
