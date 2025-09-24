# Loan Approval and Default Prediction Project

## Project Overview
This project focuses on analyzing and predicting loan approval and default risk using historical LendingClub data. The goal is to build machine learning models that can assist in credit risk assessment and loan decision-making.

## Datasets
- LendingClub accepted loans dataset
- LendingClub rejected loans dataset
- Macroeconomic indicators (CPI, GDP, Unemployment Rate, Fed Funds Rate, State Median Income)

## Features Used
- Loan details: `loan_amnt`, `purpose`, `dti`, `emp_length_num`, `State`
- Borrower details: `annual_inc`, `home_ownership`, `verification_status`
- Macroeconomic indicators: `CPIAUCSL`, `GDPC1`, `UNRATE`,`FEDFUNDS`, `State Median Income`
- Derived features: `month`, `year` extracted from `DATE`

## Models Developed
1. **Loan Approval Model**: Predicts whether a loan should be approved.
2. **Loan Approval with Risk Score Model**: Predicts loan approval by integrating borrower risk scores.
3. **Default Risk Prediction Model**: Predicts probability of default (PD), expected loss (EL), and risk-reward segment.

## Techniques Used
- Data preprocessing and feature engineering using Python (pandas, numpy)
- Machine learning using scikit-learn (Random Forest, Decision Trees)
- Handling imbalanced datasets through sampling techniques
- Performance evaluation using accuracy, ROC-AUC, and confusion matrix

## Skills Demonstrated
- Python for data analysis and modeling
- SQL for data querying and preprocessing
- Machine learning model building and evaluation
- Credit risk analytics
- Data visualization for insight extraction

## Usage
1. Load the processed datasets.
2. Train the models using scikit-learn.
3. Save models for prediction.
4. Use trained models to predict loan approval or default risk on new data.

## Note
- The project demonstrates supervised learning for loan approval and default prediction.
- Macroeconomic indicators are used to provide additional context for predictions.

