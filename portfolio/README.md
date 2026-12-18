# Bank Customer Churn Prediction

## Overview
This project predicts bank customer churn using the Kaggle "Churn Modelling" dataset. It compares a baseline classifier, Logistic Regression, and Random Forest, with evaluation appropriate for imbalanced classification.

## Research question
Can customer demographic and account features predict whether a customer will exit the bank (`Exited`)?

## Dataset
- `Churn_Modelling.csv` (10,000 rows × 14 columns). Local copy used during execution; raw data not committed to GitHub.
- Target: `Exited` (1 = churned, 0 = stayed)
- Key features: CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary
- Identifiers removed for modelling: RowNumber, CustomerId, Surname
- Source noted in materials: Kaggle (shrutimechlearn/churn-modelling)

## Methodology
- Stratified 80/20 train-test split (`random_state=42`)
- One-hot encoding (Geography, Gender) + scaling numeric features
- Models: Dummy baseline (most frequent), Logistic Regression (class_weight=balanced), Random Forest (class_weight=balanced)
- Metrics: Accuracy, Precision, Recall, F1, ROC-AUC; confusion matrix; ROC curves

## Results (executed run)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.8440 | 0.6221 | 0.5946 | 0.6080 | 0.8537 |
| Logistic Regression | 0.7140 | 0.3878 | 0.7002 | 0.4991 | 0.7772 |
| Baseline (most frequent) | 0.7965 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

*Source: `portfolio/reports/model_metrics.csv` (from executed notebook).*

## How to reproduce
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute churn_prediction.ipynb --output churn_prediction.executed.ipynb
```

## Limitations
- Imbalanced target (~20% churn); threshold/cost tuning not fully explored.
- Single hold-out split; no time-based validation.
- No causal claims; feature importance is associational.

## Authorship / attribution
- Original project materials were preserved in this folder.
- Original project materials were preserved in this folder.
- Portfolio notebook, metrics/figures, and documentation prepared by **Gopi Bellamkonda**. See `CONTRIBUTION_STATEMENT.md`.
