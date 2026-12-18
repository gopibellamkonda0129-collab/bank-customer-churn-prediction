# Theoretical Foundations

## Logistic Regression
Models P(y=1|x)=sigma(beta0+beta^T x). Trained by minimizing log-loss. Class weights adjust for imbalance.

## Random Forest
Ensemble of bootstrap-aggregated decision trees using random feature subsets. Reduces variance vs a single tree and captures non-linear interactions.

## Evaluation under imbalance
- Precision = TP/(TP+FP)
- Recall = TP/(TP+FN)
- F1 = harmonic mean of precision/recall
- ROC-AUC = ranking quality across thresholds
