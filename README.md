# Customer Churn Prediction 🔄

Predicting whether a customer will leave a service 
using Machine Learning.

## Problem Statement
Companies lose revenue when customers cancel subscriptions.
This model predicts which customers are likely to churn
so businesses can take action early.

## Dataset
- Training: 4,40,833 rows
- Testing: 64,374 rows
- Source: Kaggle

## Results
| Model | Accuracy |
|-------|----------|
| Logistic Regression | 85% |
| Random Forest | 86% |

## Key Findings
- **Support Calls** — most important feature (0.37)
- **Total Spend** — 2nd important (0.25)
- **Payment Delay** — 3rd important (0.20)

Customers who call support frequently are 
most likely to churn — improving support 
experience can reduce churn rate.

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib
- LabelEncoder, StandardScaler

## What I Learned
- LabelEncoder for categorical data
- StandardScaler — fit on train, transform on test
- Confusion Matrix & Classification Report
- Feature Importance analysis
- Overfitting detection and fixing
