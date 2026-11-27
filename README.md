# If Only, According to Whom? Investigating How DiCE Counterfactuals Align with Human Reasoning
Bachelor thesis Cognitive Science and Artificial Intelligence, Tilburg University, 2026.
Author: Pieter Joran van Hemmen. Supervisor: Fred Blain.

## Contents
| File | Content |
|---|---|
| `Code_Counterfactual_Final.ipynb` | Full analysis: data, models, DiCE counterfactuals, rubric scores, Wilcoxon tests, figures, extra calculations |
| `requirements_used.txt` | Package versions used in the final run |
| `adult/` | UCI Adult data (`adult.data`, `adult.test`) |
| `Thesis run/cfs.pkl` | Counterfactuals of the final run (11 November 2026) |
| `Thesis run/scores_per_cf.csv` | Rubric scores per counterfactual |
| `Thesis run/results_wilcoxon.csv` | Wilcoxon test results (Table III) |
| `Thesis run/run_log.json` | Run settings, seeds and timings |
| `Thesis run/fig_*` | Figures |

## How to run
1. Python 3.11.5
2. `pip install -r requirements_used.txt`, plus Jupyter (e.g. `pip install notebook`) or VS Code
3. Run the notebook from top to bottom. Generating the counterfactuals with DiCE takes about 17 minutes. To reuse the final run instead, skip the DiCE cells and load the saved counterfactuals:
   `import pickle; d = pickle.load(open("Thesis run/cfs.pkl", "rb")); cfs, queries = d["cfs"], d["queries"]`

## Data
UCI Adult dataset (Becker & Kohavi, 1996), licensed under CC BY 4.0: https://doi.org/10.24432/C5XW20
