# Data Science & Analytics Internship — DevelopersHub Corporation

This repository contains my submissions for the Phase-1 internship tasks. All five tasks
are completed as self-contained Jupyter notebooks.

Each notebook loads its dataset automatically from a public mirror, so it runs end-to-end
without any manual download. To use the original Kaggle/UCI file instead, place it in the
same folder with the filename noted in each notebook and it will be picked up first.

## Tasks

| # | Task | Type | Notebook | Headline Result |
|---|------|------|----------|-----------------|
| 1 | Iris Exploration & Visualization | EDA | `Task1_Iris_EDA.ipynb` | Petal features cleanly separate species |
| 2 | Credit Risk Prediction | Classification | `Task2_Credit_Risk_Prediction.ipynb` | Logistic Regression — 86% accuracy |
| 3 | Customer Churn Prediction | Classification | `Task3_Customer_Churn_Prediction.ipynb` | Random Forest — 86% accuracy |
| 4 | Insurance Claim Amounts | Regression | `Task4_Insurance_Claim_Prediction.ipynb` | Linear Regression — R² ≈ 0.78 |
| 5 | Personal Loan Acceptance | Classification | `Task5_Loan_Acceptance_Prediction.ipynb` | ~91% accuracy; students/retirees most likely |

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```
Open any notebook and run all cells.

## Tools
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn.
