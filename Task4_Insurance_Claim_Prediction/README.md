# Task 4: Predicting Insurance Claim Amounts

## Objective
Estimate an individual's annual medical insurance charges from personal attributes using
Linear Regression, evaluated with MAE and RMSE.

## Approach
- One-hot encoded `sex`, `smoker`, and `region`.
- Visualized how smoking, BMI, and age affect charges.
- Trained Linear Regression and evaluated with MAE, RMSE, and R².

## Results & Insights
- **MAE ≈ 4,181 | RMSE ≈ 5,796 | R² ≈ 0.78.**
- **Smoking is the dominant cost driver** — smokers' charges are far higher at every age
  and BMI. Age and BMI also raise costs, with a strong smoker × BMI interaction.
- A non-linear model would likely improve on Linear Regression given that interaction.

## Dataset
Medical Cost Personal dataset. Place `insurance.csv` beside the notebook, or it loads from
a public mirror automatically.

## Files
`Task4_Insurance_Claim_Prediction.ipynb`
