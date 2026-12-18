# Bank Customer Churn Prediction

**Gopi Bellamkonda** · Academic data science portfolio project

Customer churn classification on bank data using Logistic Regression and Random Forest with imbalance-aware metrics.

## Overview

This project cleans and encodes the bank churn dataset, documents the class imbalance, and compares baseline and tree-based models for prioritizing retention actions.

## Approach

- Cleaned and encoded categorical and numerical features.
- Compared a majority baseline, Logistic Regression, and Random Forest.
- Evaluated precision, recall, F1, ROC-AUC, confusion matrices, and feature importance.

## Key results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Random Forest | 0.8440 | 0.6221 | 0.5946 | 0.6080 | 0.8537 |
| Logistic Regression | 0.7140 | 0.3878 | 0.7002 | 0.4991 | 0.7772 |
| Baseline (most frequent) | 0.7965 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

Metrics are reproduced from `portfolio/reports/model_metrics.csv`; full outputs are in the executed notebook.

## Repository layout

- `README.md` — project overview and reproduction steps
- `.gitignore` — excludes local raw data, notes, and generated files
- `portfolio/` — complete reproducible project package
  - `notebooks/` — source and executed notebooks
  - `docs/` — methodology, results, limitations, and references
  - `reports/` — metrics, figures, and run summary
  - `requirements.txt` — pinned analysis dependencies

## Reproduce

```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute churn_prediction.ipynb --output churn_prediction.executed.ipynb
```

## Data

Kaggle Bank Customer Churn Modeling dataset. The raw CSV is retained locally and is not present in the current committed tree.

## Notes

Accuracy alone is misleading under class imbalance; recall and ROC-AUC should guide interpretation. Original local working materials are preserved outside Git; the committed tree is intentionally limited to documentation and reproducible code.

## Author

**Gopi Bellamkonda**
