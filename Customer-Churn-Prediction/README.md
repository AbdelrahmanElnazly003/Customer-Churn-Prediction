# Customer Churn Prediction

## Overview
Customer churn is a critical business problem where retaining existing customers is often more cost-effective
than acquiring new ones. This project aims to predict whether a customer is likely to churn based on demographic,
service usage, and account-related features.

## Dataset
The project uses the IBM Telco Customer Churn dataset, which contains customer-level data including contract type,
monthly charges, tenure, subscribed services, and demographic information.

## Objectives
- Analyze customer behavior and identify key factors contributing to churn
- Build a baseline machine learning model for churn prediction
- Improve model performance by addressing class imbalance
- Optimize the decision threshold to better capture churned customers
- Compare multiple models and select the most suitable one based on business impact

## Project Structure
```text
Customer-Churn-Prediction/
│
├── notebooks/
│   ├── 01_EDA_and_Data_Preparation.ipynb
│   └── 02_Modeling_and_Evaluation.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Methodology
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature encoding and scaling
- Baseline Logistic Regression model
- Improved Logistic Regression using class weights
- Threshold optimization for churn detection
- Random Forest model for comparison
- Feature importance analysis
- Model evaluation using classification metrics and ROC curves

## Results
The improved Logistic Regression model achieved a strong balance between recall and precision for churned customers.
Although overall accuracy was slightly lower, the model was more effective at identifying customers at risk of
churning, which is more valuable from a business perspective.

## Final Model Selection
The improved Logistic Regression model was selected as the final model due to:
- Better recall for churned customers
- Fewer missed churn cases (lower false negatives)
- High interpretability for business stakeholders
- Simplicity and ease of deployment

## Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## Future Improvements
- Hyperparameter tuning
- Cross-validation
- Precision-Recall curve analysis
- Model deployment as an API

## Conclusion
This project demonstrates an end-to-end machine learning workflow with a strong focus on practical,
business-driven decision making.

