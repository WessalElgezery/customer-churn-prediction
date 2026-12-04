# EDA & Data Understanding Summary — Bank Churners Dataset

## 1. Dataset Overview
- **Source:** Bank Churners Dataset (`BankChurners.csv`)
- **Dimensions:** 10,127 rows (customers) $\times$ 23 columns (attributes).
- **Target Variable:** `Attrition_Flag` (Binary classification: `Existing Customer` vs. `Attrited Customer`).

## 2. Data Quality & Leakage Findings (Action Items for Member 2)
1. **Explicit Missing Values & Duplicates:**
   - `0` explicit `NaN` / `Null` values across all 23 columns.
   - `0` exact duplicate records.
2. **Hidden Missing Values (`"Unknown"` Category):**
   - Three categorical features contain `"Unknown"` string entries instead of `NaN`:
     - `Education_Level`: **1,519** records (15.00%)
     - `Income_Category`: **1,112** records (10.98%)
     - `Marital_Status`: **749** records (7.40%)
   - *Recommendation:* Treat `"Unknown"` either as a distinct category during encoding or impute using the column mode.
3. **Irrelevant & Data Leakage Features to Drop:**
   - `CLIENTNUM`: Unique customer identifier with no predictive value.
   - `Naive_Bayes_Classifier_Attrition_Flag_..._1` and `..._2`: Pre-computed Naive Bayes output probabilities included in the raw CSV. Keeping them causes **severe data leakage** and must be removed prior to modeling.
4. **Multicollinearity:**
   - `Avg_Open_To_Buy` is nearly collinear with `Credit_Limit` ($r \approx 1.00$), as $\text{Avg\_Open\_To\_Buy} = \text{Credit\_Limit} - \text{Total\_Revolving\_Bal}$.

## 3. Target Variable & Class Imbalance (Action Items for Member 2 & 3)
- **Existing Customer (0):** 8,500 records (**83.93%**)
- **Attrited Customer / Churn (1):** 1,627 records (**16.07%**)
- **Imbalance Ratio:** ~5.22 : 1.
- *Recommendation:*
  - **Member 2:** Apply resampling techniques (such as SMOTE or Random Oversampling on the training set only) to prevent majority-class bias.
  - **Member 3:** Do not rely solely on Accuracy (Accuracy Paradox); prioritize **Recall**, **F1-Score**, **Confusion Matrix**, and **ROC-AUC**.

## 4. Key Behavioral Insights
- **Transaction Activity (`Total_Trans_Ct` & `Total_Trans_Amt`):** Strongest churn predictors. Churned customers average **44.93 transactions** ($r = -0.37$) and **$3,095.03** total spend, compared to **68.67 transactions** and **$4,654.66** for retained customers.
- **Revolving Balance & Utilization (`Total_Revolving_Bal` & `Avg_Utilization_Ratio`):** Attrited customers maintain significantly lower revolving balances (mean **$672.82** vs. **$1,256.60**) and lower credit utilization ratios (mean **0.16** vs. **0.30**).
- **Customer Service Contacts & Inactivity (`Contacts_Count_12_mon` & `Months_Inactive_12_mon`):** Higher customer service contact frequency ($r = +0.20$) and longer inactivity periods ($r = +0.15$) correlate positively with customer churn.