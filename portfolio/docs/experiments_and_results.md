# Experiments and Results

## Setup
- 10,000 rows; churn rate ~20.37%.
- Stratified train/test split: 8000/2000.

## Results (executed)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.8440 | 0.6221 | 0.5946 | 0.6080 | 0.8537 |
| Logistic Regression | 0.7140 | 0.3878 | 0.7002 | 0.4991 | 0.7772 |
| Baseline (most frequent) | 0.7965 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

Random Forest gave the best F1/ROC-AUC. Baseline accuracy is misleading because it predicts no churners.
