#🧠 Customer Churn Prediction using Machine Learning
📋 Project Overview

This project focuses on predicting customer churn for a telecom company using machine learning techniques. The goal is to identify customers likely to discontinue their service, allowing the company to take proactive retention measures.

The Random Forest model achieved the best performance with 84% accuracy, outperforming XGBoost and Decision Tree models.

#🚀 Objectives

Predict customer churn based on demographic and service-related data.

Analyze key factors influencing customer retention and churn.

Compare the performance of multiple machine learning models.

🧩 Dataset

Source: Telco Customer Churn Dataset (from Kaggle)

Rows: 7,043 customers

Columns: 21 attributes including customer demographics, account information, and service usage.

Target Variable: Churn (Yes / No)

⚙️ Project Workflow
1. Data Preprocessing

Removed irrelevant columns (e.g., customerID)

Handled missing values in the TotalCharges column

Encoded categorical features using Label Encoding

Balanced the target classes using SMOTE (Synthetic Minority Oversampling Technique)

2. Exploratory Data Analysis (EDA)

Visualized distributions, correlations, and churn patterns using Matplotlib and Seaborn

Identified key churn drivers like contract type, tenure, and monthly charges

3. Model Building & Evaluation

Models used: Decision Tree, Random Forest, XGBoost

Split data into training and testing sets (80:20 ratio)

Evaluated using Accuracy, Precision–Recall, and ROC–AUC metrics

Best Model: Random Forest — 84% accuracy

📈 Results
Model	Accuracy	Key Notes
Decision Tree	~78%	Moderate performance
Random Forest	84%	Best performing model
XGBoost	~83%	Slightly below Random Forest
🛠️  Technologies Used

Programming Language: Python

Libraries: Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn, Imbalanced-learn

📊 Key Insights

Customers with month-to-month contracts and higher monthly charges are more likely to churn.

Longer tenure customers are more likely to stay.

Automatic payment methods correlate with lower churn rates.

💡 Future Improvements

Apply hyperparameter tuning (GridSearchCV or RandomizedSearchCV) for model optimization.

Implement deep learning models (e.g., MLP) for comparison.

Deploy the model using Streamlit or Flask for real-time churn prediction.
