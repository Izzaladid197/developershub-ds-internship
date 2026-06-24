# Task 5: Personal Loan Acceptance Prediction

## Objective
Predict which customers accept a personal loan / term-deposit offer using the UCI Bank
Marketing dataset, and identify the most receptive customer groups.

## Approach
- Explored acceptance rates across age, job, and marital status.
- Label-encoded all categorical features.
- Trained Logistic Regression and a Decision Tree; evaluated with a confusion matrix and
  feature importance.

## Results & Insights
- **~91% accuracy** (Decision Tree 92%, Logistic Regression 91%). The data is heavily
  imbalanced, so recall on the "yes" class is low (~0.41) — accuracy alone is misleading.
- **Students and retired people** have the highest acceptance rates by job.
- Contact `duration` is the single strongest predictor but is only known after a call, so
  it should be excluded from a realistic targeting model to avoid leakage.

## Dataset
Bank Marketing dataset (UCI). The file is semicolon-separated. Place `bank.csv` beside the
notebook, or it loads from a public mirror automatically.

## Files
`Task5_Loan_Acceptance_Prediction.ipynb`
