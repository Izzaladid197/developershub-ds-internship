# Task 2: Credit Risk Prediction

## Objective
Predict whether a loan application is approved (proxy for default risk) using the
Loan Prediction dataset.

## Approach
- Imputed missing values: mode for categorical columns, median for numeric.
- Dropped the `Loan_ID` identifier; label-encoded categorical features.
- EDA on loan amount, education, and applicant income.
- Trained Logistic Regression and a Decision Tree; evaluated with accuracy and a
  confusion matrix.

## Results & Insights
- **Logistic Regression: 86% accuracy** (Decision Tree: 82%).
- Strong recall on approvals (0.99) but weaker on rejections (0.58) due to class imbalance.
- **Credit history** is the dominant predictor of approval.

## Dataset
Loan Prediction dataset (Kaggle). Place `loan_prediction.csv` beside the notebook, or it
loads from a public mirror automatically.

## Files
`Task2_Credit_Risk_Prediction.ipynb`
