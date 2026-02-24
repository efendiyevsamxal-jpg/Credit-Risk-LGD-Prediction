This project focuses on predicting Loss Given Default (LGD) using an end-to-end machine learning pipeline.

LGD (Loss Given Default) represents the percentage of total exposure a financial institution loses when a borrower defaults on a loan.

This project covers the complete data science lifecycle:

Data Cleaning

Outlier Detection & Treatment

Feature Engineering

Statistical Testing

Correlation Analysis

Multicollinearity Check

Model Building

Model Evaluation

Deployment-ready Prediction System

The goal is to build a robust and interpretable regression model suitable for real-world credit risk applications.

Technologies & Libraries Used

The following Python libraries were used:

NumPy – numerical operations and array handling

pandas – data manipulation and analysis

matplotlib – data visualization

seaborn – statistical plotting

SciPy – statistical testing

statsmodels – VIF calculation and statistical modeling

scikit-learn – machine learning models and evaluation

Dataset

Main dataset used for training:
lgd_data.xlsx
Deployment dataset:
lgd_data_deploy.xlsx
Target variable:
LGD%

1. Exploratory Data Analysis (EDA)

Initial analysis included:

Dataset structure inspection (head())

Statistical summary (describe())

Missing value check (isnull().sum())

At this stage:

Numeric and categorical features were identified

Data distribution was analyzed

Data consistency was verified

2. Outlier Detection & Treatment

Outliers were detected using:

Boxplots

IQR (Interquartile Range) Method

Formula:
IQR = Q3 - Q1
Lower Bound = Q1 - 1.5 * IQR
Upper Bound = Q3 + 1.5 * IQR
Instead of removing outliers, capping (winsorization) was applied:

Values above upper bound → replaced with upper bound

Values below lower bound → replaced with lower bound

This approach prevents data loss while reducing extreme value impact.

3. Feature Engineering

New features were created to improve predictive power:

1️⃣ Average Income by Region

Income_mean_by_Region

2️⃣ Average Previous Default Rate by Credit Score

These engineered features add aggregated behavioral information to the model.

4. Normality Test (Kolmogorov-Smirnov Test)
For each numeric variable:
stats.kstest()
Interpretation:

p-value > 0.05 → Data may follow normal distribution

p-value < 0.05 → Data does not follow normal distribution

This step provides statistical understanding before modeling.

Correlation Analysis
Spearman Correlation was used

Reason:

More robust to outliers

Suitable for monotonic relationships

✔ Target Correlation

Custom function selected features with:
Correlation threshold = 0.1

Intercorrelation

Highly correlated independent variables were detected using:
Threshold = 0.6
This helps reduce redundancy.

6. Multicollinearity – VIF Analysis

Variance Inflation Factor (VIF) was calculated.

Interpretation:

VIF = 1 → No multicollinearity

VIF > 5 → Moderate multicollinearity

VIF > 10 → Serious multicollinearity

This ensures model stability and reliable coefficients.

7. Categorical Encoding

Categorical variables were encoded using:
pd.get_dummies(drop_first=True)
drop_first=True prevents the Dummy Variable Trap.

8. Feature Scaling

Standardization was applied using StandardScaler:
z = (x - mean) / std
Why scaling?

Linear Regression is scale-sensitive

Improves numerical stability

Makes coefficients comparable

9. Train-Test Split
test_size = 0.2
random_state = 42

80% Training data

20% Test data

10. Model Building – Linear Regression

Model used:
LinearRegression()

Both:

Full feature model

Selected strong feature model

were trained and compared.

Key selected features:

Exposure Amount ($)

Employment History (Years)

Previous Defaults

Debt to Income Ratio (%)

Loan Term (Months)

Income ($)

11. Model Evaluation

Evaluation metrics:

✔ MAE – Mean Absolute Error
✔ MSE – Mean Squared Error
✔ RMSE – Root Mean Squared Error
✔ R² – Coefficient of Determination
✔ Adjusted R²

Train vs Test comparison was performed to check for overfitting.

12. Single Variable R² Analysis

Each feature was tested individually in a separate regression model.

For each feature:

Train R²

Test R²

This identified the most powerful predictors.

13. Deployment

Using the deployment dataset:
lgd_data_deploy.xlsx

Steps:

Selected strong features

Applied same scaler

Generated predictions

Added new column:
Predicted_LGD

Model Strengths

✔ Complete preprocessing pipeline
✔ Outlier treatment
✔ Statistical testing
✔ Multicollinearity control
✔ Feature engineering
✔ Model comparison
✔ Deployment-ready structure
