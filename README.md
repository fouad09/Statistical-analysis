# Student Alcohol Consumption and School Absences

A statistical analysis of the UCI [Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance) dataset (Cortez & Silva, 2008).

**Analytical question:** Do students who drink more alcohol, especially on weekends, miss more school days?

## Contents

| File | Description |
|------|-------------|
| `analysis.ipynb` | Notebook: data loading, descriptive statistics, three visual models, hypothesis test, and summary |
| `module_summary.pdf` | Written report: overview, methods, results, non-technical interpretation, limitations, and references |
| `student_performance_features.csv` | Dataset: 649 students, 30 features (no grade columns) |
| `requirements.txt` | Python dependencies (`pip freeze` output) |

## Approach

- **Descriptive statistics:** `describe()`, categorical counts, and histograms of key numeric variables.
- **Visual models:** histogram of absences, boxplot of absences by weekend alcohol level, and a Spearman correlation heatmap.
- **Hypothesis test:** two-sided Spearman rank correlation between weekend alcohol consumption (`Walc`) and `absences`, at α = 0.05. Spearman is used because absences are right-skewed and `Walc` is an ordinal 1–5 rating.

## Key result

Spearman ρ = 0.145, p = 0.0002, so the null hypothesis of no association is rejected. The association is positive but weak, and the data are observational, so it does not show that drinking causes absences.

## Running the notebook

Requires Python 3.11 (the version used for development).

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open `analysis.ipynb` in VS Code (select the `.venv` kernel). To use Jupyter instead, install it first with `pip install jupyterlab`, then run `jupyter lab analysis.ipynb`.

Run the notebook from this folder so it can find `student_performance_features.csv`.

## Reference

Cortez, P., & Silva, A. (2008). Using data mining to predict secondary school student performance. *Proceedings of the 5th Future Business Technology Conference (FUBUTEC 2008)*, 5–12. The full reference list is in `module_summary.pdf`.
