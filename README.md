# Bank Customer Churn Prediction

Customer churn prediction on bank data using Logistic Regression and Random Forest with imbalanced-class metrics.

## Problem
Predict which bank customers are likely to churn so retention actions can be prioritized.

## Approach
Cleaned/encoded the Kaggle churn dataset, handled class imbalance context, trained Baseline/Logistic Regression/Random Forest models, and evaluated with precision/recall/F1/ROC-AUC plus confusion matrices and feature importance.

## Results (from executed run)
| Model | Accuracy | Precision | Recall | F1 | ROC_AUC |
| --- | --- | --- | --- | --- | --- |
| Random Forest | 0.8440 | 0.6221 | 0.5946 | 0.6080 | 0.8537 |
| Logistic Regression | 0.7140 | 0.3878 | 0.7002 | 0.4991 | 0.7772 |
| Baseline (most frequent) | 0.7965 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

> Metrics are from the executed notebook run saved in `portfolio/reports/model_metrics.csv`. See the executed notebook for full outputs.

## Repository structure
- `portfolio/` — reproducible project package
  - `notebooks/churn_prediction.ipynb` — source notebook
  - `notebooks/churn_prediction.executed.ipynb` — executed notebook with outputs
  - `reports/` — metrics, summaries, and figures
  - `docs/` — methodology, results, limitations, references, data dictionary
  - `README.md` — detailed portfolio documentation
  - `CONTRIBUTION_STATEMENT.md` — authorship statement
- `README.md` — this file
- `LICENSE` — MIT license

## How to run
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute churn_prediction.ipynb --output churn_prediction.executed.ipynb
```

## Data
Kaggle Bank Customer Churn Modeling dataset (`Churn_Modelling.csv`, 10,000 rows). Local copy used for execution; see portfolio README for source.

## Notes / limitations
- This is an academic/portfolio project; see `portfolio/docs/limitations.md` for full limitations.
- Original local working materials were kept locally but are excluded from GitHub to keep the repo clean.

## Author
**Gopi Bellamkonda**
