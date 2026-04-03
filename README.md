# Breast Cancer Classification with Scikit-Learn

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)

Train and evaluate several classifiers on the Wisconsin breast prognostic dataset (`Wisconsin_breast_prognostic.csv`).

## Languages & tools

| Category | Stack |
|:---|:---|
| **Language** | **Python** 3.7+ |
| **Notebook** | **Jupyter** (`.ipynb` workflow) |
| **ML / stats** | **scikit-learn** — `LinearRegression`, `RandomForestClassifier`, `SVC`, `StandardScaler`, `PCA`, `GridSearchCV`, `train_test_split`, metrics |
| **Data** | **pandas**, **NumPy** |
| **Packaging** | **pip** + `requirements.txt` |
| **Editor (optional)** | VS Code, JupyterLab, or any IDE that runs notebooks |

## Requirements

- **Python** ≥ 3.7  
- **scikit-learn** ≥ 0.22 (see `requirements.txt` for pinned dependency versions)  
- **pandas**, **numpy**, and the other libraries imported in the main notebook’s import cell (keep that block unchanged if your environment requires it)

Install dependencies (from this directory):

```bash
pip install -r requirements.txt
```

## Notebook layout

| Part | Class | What it covers |
|------|--------|----------------|
| Data | `Data` | Load CSV, split features/target, `train_test_split` (70/30, `random_state=614`) |
| Linear regression | `LinearRegressionModel` | `LinearRegression`, binary classification via thresholding at 0.5 (not `np.round`) |
| Random forest | `RFClassifier` | `RandomForestClassifier`, accuracies, feature importances, `GridSearchCV` for `n_estimators` and `max_depth` |
| SVM | `SupportVectorMachine` | `StandardScaler`, `SVC`, `GridSearchCV` for `kernel` and `C`, CV metrics from `cv_results_` |
| PCA | `PCAClassifier` | PCA (`n_components=8`, `svd_solver='full'`), explained variance, singular values, cumulative variance, top PC1 contributors |

Also set **`GaTech.GTusername()`** in the notebook to your **Georgia Tech username** (not your 9-digit GTID).

## Data

- Dataset path used by `tests.py`: **`data/Wisconsin_breast_prognostic.csv`**  
- Run the notebook from **this project directory** so relative paths resolve.

## Running checks

Cells at the bottom of each exported section invoke `tests.py`. In Jupyter or VS Code:

1. Open the main notebook in this folder  
2. Run cells in order (or **Run All**)

Ensure the working directory is the folder that contains `data/` so the CSV loads correctly.

## Submission notes

- Remove **debug** `print` / `display` / `show` calls you add yourself before uploading work.  
- Do **not** alter `#export` blocks or add code above them unless your instructions allow it.  
- Keep default parameter usage where the spec asks for it; only apply thresholding for linear regression where that section allows it.

## Files

| File | Role |
|------|------|
| Main notebook (`.ipynb`) | Implementation and runnable workflow |
| `tests.py` | Smoke tests for each class (run via the notebook) |
| `requirements.txt` | Dependency versions |
| `data/Wisconsin_breast_prognostic.csv` | Dataset (30 features + label `y`) |
