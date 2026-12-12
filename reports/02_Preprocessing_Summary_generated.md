# Preprocessing Summary (generated from the notebook run)

- Dataset: 10,127 rows x 23 columns; missing: 0; duplicates: 0
- Removed: `CLIENTNUM`, `Avg_Open_To_Buy`, two `Naive_Bayes_...` leakage columns -> 18 features + target
- Split: stratified 80/20, random_state=42; train 8,101 (churn 1302 (16.07%)), test 2,026 (churn 325 (16.04%))
- Scaling and encoders fitted on the training set only; scaling happens before SMOTENC
- SMOTENC on the training set only: 6799 (50.00%) existing vs 6799 (50.00%) attrited; resampled file shuffled; test set untouched
- Model features: 31 (13 numeric + 18 one-hot)

## One-hot baselines (dropped category per column)
- `Gender`: baseline (code 0) = `F`
- `Education_Level`: baseline (code 0) = `College`
- `Marital_Status`: baseline (code 0) = `Divorced`
- `Income_Category`: baseline (code 0) = `$120K +`
- `Card_Category`: baseline (code 0) = `Blue`
Full code -> label table: `data/processed/feature_mapping.csv`; readable names: `feature_names_readable.txt`.

## Feature selection evidence
Numeric pairs with |r| >= 0.80:
- `Total_Trans_Amt` / `Total_Trans_Ct`: |r| = 0.81

Near-zero mutual information: `Gender__M`, `Customer_Age`, `Income_Category__$60K - $80K`, `Education_Level__Doctorate`, `Income_Category__Less than $40K`, `Marital_Status__Married`, `Marital_Status__Single`, `Income_Category__$80K - $120K`, `Marital_Status__Unknown`, `Education_Level__Graduate`, `Income_Category__$40K - $60K`, `Income_Category__Unknown`, `Card_Category__Silver`, `Education_Level__Unknown`, `Card_Category__Gold`, `Card_Category__Platinum`, `Education_Level__High School`, `Education_Level__Uneducated`, `Education_Level__Post-Graduate`, `Dependent_count`, `Credit_Limit`. No feature was dropped automatically.

## Saved for new customers
`models/preprocessor.joblib` (scaler, ordinal encoder, one-hot encoder, column lists). Unseen categories become all-zero one-hot rows.

## Caveat
`Total_Ct_Chng_Q4_Q1` and `Months_Inactive_12_mon` describe behaviour close to churn time, so real-world early-warning performance will be lower than reported scores.
