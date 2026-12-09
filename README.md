# Salary Prediction & Regression Analysis (ISE 291)

## Project Objectives
This project analyzes the **Ask A Manager Salary Survey 2021** dataset to identify key drivers of annual compensation and build predictive regression models for `Annual_Salary_USD`. Specifically, the project aims to:
1. Clean, standardize, and explore real-world salary survey responses across industries, roles, experience levels, and education tiers.
2. Compare **Multiple Linear Regression (MLR)**, **Ridge Regression**, and **Lasso Regression** to determine which model generalizes best on unseen data.
3. Provide interpretable insights into how experience, education, and industry influence annual compensation.

## Repository Structure
- `Project_ISE291_T261_(10)_(1).ipynb` — Main Jupyter Notebook containing data discovery, cleaning, currency conversion, exploratory data analysis (EDA), feature encoding, and regression modeling.
- `Ask A Manager Salary Survey 2021...` — Raw survey dataset used for the analysis.
- `README.md` — Summary of project objectives, methodology, and key findings.

## Methodology
- **Data Cleaning & Scope:** Filtered and cleaned the raw survey from **28,246 rows × 18 columns** down to **22,754 rows × 11 columns**.
- **Currency Standardization:** Converted salaries and additional compensation to USD using 2021 average exchange rates (dropping 61 rows with missing or ambiguous currencies).
- **Missing Value Imputation:** Imputed missing values in `Additional_Compensation_USD` using the median (`$1,000`).
- **Outlier Filtering:** Applied a lower salary floor of `$1,000` and upper IQR thresholds (`$184,957.45` for annual salary; `$25,000` for additional compensation) to control extreme right-skewness.
- **Feature Engineering & Encoding:** Ordinally encoded `Education` (`0` to `4`) and grouped long-tail categories in `Country` (top 10 + `Other`) and `Industry` (top 20 + `Other`) to reduce feature sparsity.
- **Model Evaluation:** Split the dataset **80% training / 20% testing** across six core predictors and evaluated MLR, Ridge, and Lasso using R² and Root Mean Squared Error (RMSE).

## Key Findings
- **Best Performing Model:** **Ridge Regression** was selected as the final model, achieving a test **R² = 0.3205** and test **RMSE = $27,576.42**.
- **Compensation Drivers:** Experience level, education tier, and industry sector show strong positive associations with annual salary, while salary distributions remain moderately right-skewed even after outlier filtering.
- **Limitations:** Roughly 32% of salary variance is explained by the modeled features; remaining variance reflects unmodeled factors such as granular job seniority, local cost-of-living differences, company size, and non-linear interactions.

## References
- Green, A. (2021). *How much money do you make?* Ask a Manager. https://www.askamanager.org/2021/04/how-much-money-do-you-make-4.html
