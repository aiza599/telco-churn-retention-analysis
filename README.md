Telco Customer Churn, Pricing & Retention Analysis

This project analyzes the IBM Telco Customer Churn dataset and builds Machine Learning models for:

Predicting customer churn (Classification)

Predicting monthly charges (Regression)

Comparing missing-value strategies (Drop vs Fill)

Detecting data leakage using TotalCharges

Evaluating multiple ML algorithms

Project Workflow

1. Data Insights

Dataset shape

Data types

Class distribution

Missing value inspection

2. Data Cleaning

Convert TotalCharges from text to numeric

Handle blank values

Remove customer identifiers

3. Missing Value Analysis

Two approaches are compared:

Drop missing rows

Fill missing values

The better-performing strategy is selected.

4. Feature Encoding

OneHotEncoder

StandardScaler

ColumnTransformer Pipeline

5. Regression Models

Target:

MonthlyCharges

Models:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

XGBoost Regressor

Metrics:

R² Score

MSE

RMSE

MAE

6. Churn Classification

Target:

Churn

Models:

Logistic Regression

Decision Tree

Random Forest

XGBoost

Metrics:

Accuracy

Precision

Recall

F1 Score

ROC-AUC

7. Leakage Demonstration

Two churn models are trained:

Model A: With TotalCharges

Model B: Without TotalCharges

This demonstrates how derived features can artificially improve performance.

Tech Stack

Python

Pandas

NumPy

Scikit-Learn

XGBoost

Matplotlib

Seaborn

Dataset

IBM Telco Customer Churn Dataset

Author

Aiza NoorBS Artificial Intelligence
