# Breast cancer classification

Classifies tumours as benign or malignant using the public Wisconsin dataset in scikit-learn (569 samples, 30 features).

| Model (5-fold CV on training data) | Recall | Precision |
|---|---|---|
| Logistic regression | 0.95 | 0.98 |
| SVM | 0.95 | 0.98 |
| Random forest | 0.94 | 0.96 |

**Test set (logistic regression, 114 cases):** recall 0.93, precision 0.97; 3 cancers missed, 1 false alarm.

**Limitations:** small, single dataset; no external validation; default model settings. Not for clinical use.
