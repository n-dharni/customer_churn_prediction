# Customer Churn Prediction Using Machine Learning

## Project Overview

Customer churn refers to the situation where customers stop using a company's products or services.

Retaining existing customers is important for businesses because acquiring new customers can be more expensive than retaining existing ones.

This project aims to develop a Machine Learning-based Customer Churn Prediction system that identifies customers who are likely to leave a telecommunications service provider.

The project uses customer demographics, account information, service subscriptions, and billing details to predict customer churn.

## Problem Statement

Telecommunication companies face challenges in identifying customers who are likely to discontinue their services.

The objective of this project is to build a predictive model that:

- Identifies customers who are likely to churn.
- Analyzes factors influencing customer churn.
- Compares multiple Machine Learning algorithms.
- Handles class imbalance in the dataset.
- Evaluates model performance using appropriate metrics.
- Helps businesses make data-driven customer retention decisions.

## Dataset Description

**Dataset:** Telco Customer Churn

**Source:** Kaggle — IBM Sample Dataset

The dataset contains information about 7,043 telecommunications customers and 21 columns.

Each row represents an individual customer.

### Dataset Features

The features can be divided into three major categories:

**1. Customer Demographics**
- Gender
- Senior Citizen
- Partner
- Dependents

**2. Services Information**
- Phone Service
- Multiple Lines
- Internet Service
- Online Security
- Online Backup
- Device Protection
- Tech Support
- Streaming TV
- Streaming Movies

**3. Account and Billing Information**
- Tenure
- Contract
- Paperless Billing
- Payment Method
- Monthly Charges
- Total Charges

**Target Variable:** `Churn`

- Yes: Customer has left the company.
- No: Customer has continued using the service.

The `customerID` column is excluded from model training because it is an identifier rather than a predictive customer attribute.

## Project Workflow

### 1. Data Collection
- Obtained the Telco Customer Churn dataset.
- Loaded the dataset using Pandas.
- Examined the dataset structure and feature information.

### 2. Exploratory Data Analysis (EDA)
- Analyzed numerical and categorical features.
- Studied customer churn distribution.
- Visualized relationships between customer attributes and churn.
- Identified patterns associated with customer attrition.

### 3. Data Preprocessing
- Handled missing and blank values.
- Removed unnecessary identifier columns.
- Encoded categorical variables.
- Prepared numerical and categorical features for model training.

### 4. Handling Class Imbalance
- Examined the distribution of churn and non-churn customers.
- Applied downsampling techniques to address class imbalance.

### 5. Model Development
Implemented and compared multiple classification algorithms:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

### 6. Model Optimization
- Hyperparameter tuning.
- Stratified K-Fold Cross-Validation.
- Overfitting analysis.
- Model performance comparison.

### 7. Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

### 8. Model Explainability

SHAP (SHapley Additive exPlanations) can be used to understand feature contributions and identify the factors influencing model predictions.

## Technologies and Libraries

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Gradient Boosting | XGBoost |
| Class Imbalance | Imbalanced-learn |
| Model Explainability | SHAP |
| Model Persistence | Joblib |
| Development Environment | Google Colab, Jupyter Notebook |
| Version Control | Git, GitHub |

## Project Structure

```text
customer-churn-prediction/
│
├── proj_CCP_ML.ipynb
│
├── requirements.txt
│
├── README.md
│
└── .gitignore
```

## Expected Outcome

The project aims to develop a machine learning model that predicts whether a customer is likely to leave a telecommunications service provider.

The predictions and feature analysis can help businesses identify customers who may require targeted retention strategies.

## Future Enhancements

- Develop an interactive Streamlit application.
- Allow users to enter customer information and receive churn predictions.
- Display churn probability.
- Integrate SHAP-based explanations.
- Deploy the application online.

## Dataset Acknowledgement

The project uses the Telco Customer Churn dataset distributed through Kaggle and based on IBM sample data.

Dataset Source: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
