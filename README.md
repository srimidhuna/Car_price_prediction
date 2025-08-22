Ridge vs OLS – Car Price Prediction

📌 Problem Statement

A car dealer wants to predict car prices based on multiple correlated features. Using Ordinary Least Squares (OLS) may cause overfitting when features are highly correlated. To address this, Ridge Regression with cross-validation is applied.

📊 Dataset

Source: Provided dataset (cars_ridge.csv)

Features:

mileage, engine_size, horsepower, torque, doors, airbags, weight, fuel_efficiency, brand_score, luxury_index

Target:

price_k (Car price in thousands)

🔎 Approach

Data Preparation

Split dataset into training and testing sets.

Modeling

Fit OLS (Linear Regression).

Fit Ridge Regression with cross-validation to choose the best regularization parameter alpha.

Evaluation

Compare R² scores (Train vs Test) to check overfitting.

Extract final coefficients and intercept for Ridge.

⚙️ Implementation Steps

Load dataset.

Perform train-test split.

Fit OLS model → Get train & test R².

Fit RidgeCV model → Automatically select best alpha.

Compare results → Ridge should reduce overfitting compared to OLS.

📈 Expected Output

OLS Results: High Train R², lower Test R² (overfitting).

Ridge Results: Balanced Train & Test R², lower variance, better generalization.

Best Ridge Alpha: Selected via cross-validation.

Coefficients & Intercept: Reported for Ridge.

🚀 How to Run
pip install pandas scikit-learn matplotlib
python ridge_vs_ols.py
✅ Conclusion

OLS may overfit when features are correlated.

Ridge Regression penalizes large coefficients, improving generalization.

Cross-validation ensures the optimal alpha is chosen automatically.
