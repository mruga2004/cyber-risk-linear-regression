# Cyber Risk Score — Simple Linear Regression Baseline

A quick end-to-end **Simple Linear Regression** baseline built in **Google Colab** using `scikit-learn` on the *Cyber Attack Detection & Risk Prediction Dataset* (`kagglehub`).

## Objective
Model the linear relationship between **Security Maturity** (`Security_Maturity`) and **Cyber Risk Score** (`Cyber_Risk_Score`) as a baseline ML workflow.

## Model & Evaluation Metrics
- **Model:** `sklearn.linear_model.LinearRegression`
- **Intercept (`b0`):** `69.2769`
- **Slope (`b1`):** `-0.3116`
- **MAE:** `14.8178`
- **MSE:** `329.6142`
- **RMSE:** `18.1553`
- **R² Score:** `0.0901`

## Key Takeaways
- `Security_Maturity` has a negative linear relationship with `Cyber_Risk_Score`, but explains only **9.01%** of the variance on its own.
- Because `Security_Maturity` is discretized into steps (`0, 20, 40, 60, 80, 100`), a simple linear regression produces horizontal prediction bands rather than fine-grained risk estimates.
- **Next steps:** Expand to Multiple Linear Regression or tree/ensemble models using additional risk drivers (`CVSS_Score`, `Open_Vulnerabilities`, `ThirdParty_Risk`, `Insider_Risk`).
