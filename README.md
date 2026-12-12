# Customer Churn Prediction (Bank Churners)

Binary classification of `Attrition_Flag` (10,127 customers, 23 raw columns ->
18 input features + target after removing the id, two leaking Naive Bayes columns
and the redundant `Avg_Open_To_Buy`).

## Setup and run order
```bash
pip install -r requirements.txt
# put BankChurners.csv in data/raw/
# run in order, from the notebooks/ folder:
#   01_eda_data_understanding.ipynb      (your existing EDA)
#   02_data_preprocessing.ipynb          (your original cells + appended additions) -> data/processed/, models/preprocessor.joblib
#   03_Model_Training_Evaluation.ipynb   -> models/, results/, visuals/modeling/, predictions/, reports/03_*.md
python predict_new.py new_customers.csv out.csv     # score NEW raw customers
```

## Structure
```
classification-customer-churn/
├── data/raw/BankChurners.csv
├── data/processed/        X_/y_ train/test (+ *_scaled, *_resampled), X_train_raw.csv / X_test_raw.csv,
│                          feature_names.txt, feature_names_readable.txt, feature_mapping.csv, mutual_information.csv
├── models/                preprocessor.joblib, best_churn_model.joblib (raw row -> probability),
│                          trained_classification_models.joblib, best_model_info.json
├── notebooks/
│   ├── 01_eda_data_understanding.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_Model_Training_Evaluation.ipynb
│   └── outputs/results/   CV + test metrics, confusion matrices, feature importance, sample predictions
├── visuals/{eda,model,preprocessing}/
├── reports/               01_EDA_Insights_Summary.md, 02_Preprocessing_Summary.md,
│                          02_Preprocessing_Summary_generated.md, 03_Model_Summary.md
├── predict_new.py         score NEW raw customers (run from the project root)
├── requirements.txt
└── README.md
```
(`notebooks/outputs/models/` is no longer used; delete it or set `MODEL_DIR` to it in notebook 03.)

## Key design decisions
- Split first, then fit everything on the training set only.
- Scaling happens **before** SMOTENC; SMOTENC is refit inside each CV fold (no leakage).
- `log1p` on `Credit_Limit`, `Total_Trans_Amt`, `Total_Amt_Chng_Q4_Q1`, `Total_Ct_Chng_Q4_Q1`.
- `Unknown` is its own category; one-hot columns are `Column__Category`, baselines in `feature_mapping.csv`.
- Imbalance strategies compared by CV: none / `class_weight='balanced'` / SMOTENC.
  Models and threshold are chosen on training data only; the test set is scored once.
- Caveat: Q4/Q1-change and inactivity features are measured close to churn time, so real
  early-warning performance will be lower than the reported scores.

## Note on old files
If `data/processed/` still holds files from the first version (`Y_train.csv`, `Y_test.csv`, `Y_train_resampled.csv`),
delete them: the notebooks now write lowercase `y_*.csv` names, and on Linux both spellings are different files.