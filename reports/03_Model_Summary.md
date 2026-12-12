# Modeling Summary

## Setup
- Train 8,101 rows / test 2,026 rows (stratified 80/20, seed 42); test set contains 325 churners.
- Pipeline per model: log1p + scaling + ordinal -> [SMOTENC] -> one-hot -> model. SMOTENC is refit inside every CV fold (no leakage).
- Strategies compared by 5-fold stratified CV on the training set: none, class_weight, smotenc.
- Strategy per model chosen by CV PR-AUC; decision threshold tuned on out-of-fold predictions; the best model is chosen by CV F1. The test set is used once.

## Cross-validation results (training data)
| model | strategy | precision | recall | f1 | roc_auc | pr_auc | f1_gap_train_minus_cv |
|---|---|---|---|---|---|---|---|
| Logistic Regression | none | 0.7939 | 0.6352 | 0.7050 | 0.9363 | 0.7967 | 0.0048 |
| Logistic Regression | class_weight | 0.5419 | 0.8618 | 0.6652 | 0.9365 | 0.7894 | 0.0017 |
| Logistic Regression | smotenc | 0.5536 | 0.8295 | 0.6639 | 0.9293 | 0.7694 | 0.0047 |
| Decision Tree | none | 0.8393 | 0.7635 | 0.7992 | 0.9596 | 0.8443 | 0.0290 |
| Decision Tree | class_weight | 0.6413 | 0.8963 | 0.7462 | 0.9560 | 0.8233 | 0.0363 |
| Decision Tree | smotenc | 0.6918 | 0.8718 | 0.7704 | 0.9587 | 0.8147 | 0.0310 |
| Random Forest | none | 0.9230 | 0.7827 | 0.8468 | 0.9872 | 0.9439 | 0.1412 |
| Random Forest | class_weight | 0.8504 | 0.9032 | 0.8758 | 0.9875 | 0.9376 | 0.0929 |
| Random Forest | smotenc | 0.8724 | 0.8641 | 0.8681 | 0.9869 | 0.9363 | 0.1252 |

## Test-set results
| Model | Strategy | Threshold | Accuracy | Precision | Recall | F1-score | ROC-AUC | PR-AUC (Average Precision) |
|---|---|---|---|---|---|---|---|---|
| Logistic Regression | none | 0.50 | 0.9156 | 0.8105 | 0.6185 | 0.7016 | 0.9320 | 0.7741 |
| Logistic Regression | none | 0.35 (tuned on CV) | 0.9131 | 0.7443 | 0.6985 | 0.7206 | 0.9320 | 0.7741 |
| Decision Tree | none | 0.50 | 0.9339 | 0.8282 | 0.7415 | 0.7825 | 0.9574 | 0.8472 |
| Decision Tree | none | 0.35 (tuned on CV) | 0.9319 | 0.7968 | 0.7723 | 0.7844 | 0.9574 | 0.8472 |
| Random Forest | none | 0.50 | 0.9526 | 0.9321 | 0.7600 | 0.8373 | 0.9843 | 0.9418 |
| Random Forest | none | 0.36 (tuned on CV) | 0.9541 | 0.8432 | 0.8769 | 0.8597 | 0.9843 | 0.9418 |

## Selected model
**Random Forest** (strategy `none`, threshold 0.36): test precision 0.843, recall 0.877, F1 0.860, ROC-AUC 0.984, PR-AUC 0.942.

## Reference: original baseline (SMOTENC applied once up front, default models, threshold 0.5)
| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC | PR-AUC (Average Precision) |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.8598 | 0.5443 | 0.7754 | 0.6396 | 0.9121 | 0.7113 |
| Decision Tree | 0.9250 | 0.7537 | 0.7908 | 0.7718 | 0.9013 | 0.6785 |
| Random Forest | 0.9531 | 0.8616 | 0.8431 | 0.8523 | 0.9845 | 0.9371 |

## Notes and limitations
- Accuracy is not used for selection (churners are about 16% of customers); recall, F1 and PR-AUC matter more.
- With about 325 churners in the test set, differences of a few points between models are within noise.
- `Total_Ct_Chng_Q4_Q1`, `Total_Trans_Ct` and `Months_Inactive_12_mon` describe behaviour close to the time of churn, so real-world early-warning performance would be lower than these scores.
- The saved model takes raw customer rows: `python predict_new.py new_customers.csv`.
