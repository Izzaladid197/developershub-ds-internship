# Task 3: Customer Churn Prediction (Bank Customers)

## Objective
Identify bank customers likely to leave (churn) and understand the factors driving it,
using the Churn Modelling dataset.

## Approach
- Dropped identifier columns (`RowNumber`, `CustomerId`, `Surname`).
- Label-encoded `Gender`; one-hot encoded `Geography`.
- Trained a Random Forest classifier; evaluated with a confusion matrix and analyzed
  feature importance.

## Results & Insights
- **Random Forest: 86% accuracy.** Because the data is imbalanced (most customers stay),
  recall on actual churners is lower (0.45), so accuracy overstates real performance.
- Most important churn drivers: **age, account balance, number of products, and activity
  status**. Older, less active customers are likelier to leave.

## Dataset
Churn Modelling dataset (Kaggle). Place `Churn_Modelling.csv` beside the notebook, or it
loads from a public mirror. Column names are normalized across dataset versions.

## Files
`Task3_Customer_Churn_Prediction.ipynb`
