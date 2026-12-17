# Loan Approval Prediction

An end-to-end Machine Learning project that predicts loan approval decisions (**Yes / No**) based on applicant financial and credit profiles to support faster and more consistent credit evaluation.

## Project Overview
Financial institutions review hundreds of loan applications manually, which can slow down processing and lead to inconsistent decisions. Using a dataset of **614 loan applications**, this project cleans and prepares applicant features, compares classification models, and saves the final preprocessing scaler and trained model for reuse.

## Data Preprocessing & Feature Engineering
- Handled missing values and cleaned applicant attributes for reliable modeling.
- Engineered a **`Total_Income`** feature to capture overall repayment capacity more clearly.
- Standardized numerical features using **`StandardScaler`** and saved the fitted scaler as `loan_scaler.joblib`.

## Models & Evaluation Results
Two baseline classification models were trained and evaluated on the prepared dataset:

| Model | Accuracy | Status |
| :--- | :---: | :--- |
| **Logistic Regression** | **86.18%** | Selected Final Model (`loan_approval_log_model.joblib`) |
| **Random Forest** | **85.37%** | Benchmark Comparison Model |

**Logistic Regression** achieved the highest overall accuracy (**86.18%**) while offering clear interpretability and fast execution.

## Key Insights
1. **`Credit_History`** is the single strongest driver of loan approval decisions.
2. **`Total_Income`** ranks second in importance as a core indicator of financial repayment ability.

## Practical Value & Recommendations
- **Faster Initial Screening:** Automate early filtering on clear-cut applications to reduce manual review time.
- **Decision Support Workflow:** Pair `loan_approval_log_model.joblib` with `loan_scaler.joblib` inside a credit officer support workflow rather than replacing human judgment completely.
- **Manual Review on Borderline Cases:** Route applicants with borderline income or uncertain credit profiles for specialist review before final approval.

## Repository Contents
- `Loan_Approval_Prediction.ipynb` — Full notebook covering data cleaning, feature engineering, exploratory analysis, model training, and evaluation.
- `loan_scaler.joblib` — Saved `StandardScaler` object for consistent input scaling.
- `loan_approval_log_model.joblib` — Saved final `Logistic Regression` classification model (**86.18%** accuracy).
