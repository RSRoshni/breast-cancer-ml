# Breast cancer classification

Classifies breast tumours as benign or malignant from cell nucleus measurements.

**Method:** feature scaling and logistic regression, compared with SVM and random forest.

**Data:** [Breast Cancer Wisconsin (Diagnostic)](https://doi.org/10.24432/C5DW2B) by Wolberg et al. (CC BY 4.0).

**Evaluation:** 80/20 stratified split. Models were compared by 5-fold cross-validation on the training data, and logistic regression was tested on 114 cases. Scores are for the malignant class.

| Model (5-fold CV on training data) | Recall | Precision |
|---|---|---|
| Logistic regression | 0.95 | 0.98 |
| SVM | 0.95 | 0.98 |
| Random forest | 0.94 | 0.96 |

**Test set (logistic regression, 114 cases):** recall 0.93, precision 0.97; F1 score 0.95 3 cancers missed, 1 false alarm.

**Limitations:** small, single dataset; no external validation; default model settings; not for clinical use.

**Future work:** tuning the decision threshold to miss fewer cancers, using the training data only.
