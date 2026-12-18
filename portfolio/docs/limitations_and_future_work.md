# Limitations and Future Work

- Single hold-out split; use stratified k-fold CV for stability.
- No threshold tuning for business costs.
- No SMOTE/undersampling comparison; class_weight only.
- No calibration analysis.
- Dataset is static; real churn modelling needs temporal features and leakage controls.
- Future: gradient boosting, cost-sensitive learning, SHAP explanations, monitoring.
