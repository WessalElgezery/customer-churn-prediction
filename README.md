# Customer Churn Prediction (Classification Task)

A Data Mining classification project aimed at predicting bank customer attrition (`Attrition_Flag`) using the **Bank Churners** dataset (10,127 records, 23 features).

## Repository Structure

```text
classification-customer-churn/
│
├── data/
│   ├── raw/
│   │   └── BankChurners.csv                  # Original raw dataset
│   └── processed/ 8 .csv files + features_names.txt                            # Preprocessed train/test splits (Member 2)
│
├── models/
│   
|
├── notebooks/
│   ├── 01_eda_data_understanding.ipynb       # Member 1: EDA & Data Understanding
│   ├── 02_data_preprocessing.ipynb           # Member 2: Cleaning, Encoding & Splitting
│   └── 03_modeling_evaluation.ipynb          # Member 3: Model Training & Evaluation
│
├── outputs/
|    ├── models/                                 
│    └── results/
|
├── visuals/
|    ├── eda/
|    ├── model/                                 # Exported EDA visualizations
│    └── preprocessing/                       # some visuals for understanding the data better                          
│
├── reports/
│   ├── 01_EDA_Insights_Summary.md            # Detailed EDA findings & handoff notes
│   ├── 02_Preprocessing_Summary.md           # All of the preprocessing details and steps 
│   └── 03_Model_Summary.md
├── requirements.txt                          # Python dependencies
└── README.md