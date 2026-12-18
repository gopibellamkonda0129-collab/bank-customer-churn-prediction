# Methodology

- Data: `Churn_Modelling.csv` (10k rows). Target: `Exited`.
- Dropped identifiers: RowNumber, CustomerId, Surname.
- Split: stratified 80/20, random_state=42.
- Preprocessing: OneHotEncoder for Geography/Gender; StandardScaler for numeric features.
- Models: DummyClassifier (most_frequent), LogisticRegression (class_weight=balanced), RandomForestClassifier (300 trees, class_weight=balanced).
- Metrics: Accuracy, Precision, Recall, F1, ROC-AUC; confusion matrix and ROC curves.
