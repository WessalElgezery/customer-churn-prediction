# Data Preprocessing Summary

## 1. Dataset verification
- Source: `data/raw/BankChurners.csv`
- Original dimensions: 10,127 rows × 23 columns
- Explicit missing values: 0
- Duplicate rows: 0
- Target: `Attrition_Flag` (`Existing Customer` = 0, `Attrited Customer` = 1)

## 2. Removed columns
- `CLIENTNUM`
- `Avg_Open_To_Buy`
- `Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_1`
- `Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_2`

The identifier was removed because it does not represent customer behavior. The Naive Bayes prediction columns were removed to prevent target leakage. `Avg_Open_To_Buy` was removed because it is derived from `Credit_Limit` and `Total_Revolving_Bal`.

## 3. Handling Unknown values
`Unknown` was retained as a valid category in `Education_Level`, `Income_Category`, and `Marital_Status`. These values were not mode-imputed or treated as blank values. No explicit missing values were present in the source dataset.

## 4. Encoding
- Target: `Existing Customer` → 0; `Attrited Customer` → 1.
- Categorical inputs: Gender, Education_Level, Marital_Status, Income_Category, Card_Category.
- Categorical values were ordinal-encoded temporarily for SMOTENC, then one-hot encoded using `drop='first'`.
- Numeric inputs: Customer_Age, Dependent_count, Months_on_book, Total_Relationship_Count, Months_Inactive_12_mon, Contacts_Count_12_mon, Credit_Limit, Total_Revolving_Bal, Total_Amt_Chng_Q4_Q1, Total_Trans_Amt, Total_Trans_Ct, Total_Ct_Chng_Q4_Q1, Avg_Utilization_Ratio.
- One-hot encoding was fitted on training data only.

## 5. Feature selection
A numeric correlation matrix was generated from the training set only. Remaining pairs with absolute correlation >= 0.90:
No remaining numeric feature pairs had |correlation| >= 0.90.

No additional features were automatically dropped based only on correlation. The four columns listed above were removed for identifier, leakage, and redundancy reasons.

## 6. Train/test split
- Test size: 20%
- Training rows: 8,101
- Test rows: 2,026
- Stratified: Yes
- Random state: 42

Training class distribution before resampling:
- Existing Customer (0): 6799 (83.93%)
- Attrited Customer (1): 1302 (16.07%)

Test class distribution (untouched):
- Existing Customer (0): 1701 (83.96%)
- Attrited Customer (1): 325 (16.04%)

## 7. Imbalance handling
- Method: SMOTENC
- Applied to: training data only
- Random state: 42
- Training distribution after SMOTENC:
- Existing Customer (0): 6799 (50.00%)
- Attrited Customer (1): 6799 (50.00%)
- Test set: not resampled.

SMOTENC was selected because the source features include categorical variables. Numeric features were standardized using parameters learned from the training set only.

## 8. Final model feature list (31 features)
- `Customer_Age`
- `Dependent_count`
- `Months_on_book`
- `Total_Relationship_Count`
- `Months_Inactive_12_mon`
- `Contacts_Count_12_mon`
- `Credit_Limit`
- `Total_Revolving_Bal`
- `Total_Amt_Chng_Q4_Q1`
- `Total_Trans_Amt`
- `Total_Trans_Ct`
- `Total_Ct_Chng_Q4_Q1`
- `Avg_Utilization_Ratio`
- `Gender_1`
- `Education_Level_1`
- `Education_Level_2`
- `Education_Level_3`
- `Education_Level_4`
- `Education_Level_5`
- `Education_Level_6`
- `Marital_Status_1`
- `Marital_Status_2`
- `Marital_Status_3`
- `Income_Category_1`
- `Income_Category_2`
- `Income_Category_3`
- `Income_Category_4`
- `Income_Category_5`
- `Card_Category_1`
- `Card_Category_2`
- `Card_Category_3`

## 9. Saved outputs
All files are under `data/processed/`:
- `X_train.csv`, `y_train.csv` — original training set, unscaled
- `X_test.csv`, `y_test.csv` — untouched test set, unscaled
- `X_train_scaled.csv`, `X_test_scaled.csv` — scaled numeric features
- `X_train_resampled.csv`, `y_train_resampled.csv` — SMOTENC-balanced training set
- `feature_names.txt` — final feature names

Visuals:
- `visuals/preprocessing/numeric_correlation_heatmap.png`
- `visuals/preprocessing/class_distribution_before_after_smotenc.png`
