# Explainable Credit Risk Prediction using Machine Learning

## Overview
This project focuses on building an **Explainable AI (XAI)-based Credit Risk Prediction System** to determine whether a loan applicant is likely to repay a loan (**Good Credit Risk**) or default (**Bad Credit Risk**).

Unlike traditional black-box machine learning systems, this project emphasizes **transparency, interpretability, and fairness** in automated financial decision-making.

The system predicts credit risk using multiple machine learning models and explains predictions using **SHAP** and **LIME**.

---

## Problem Statement
Banks and financial institutions face challenges in approving or rejecting loan applications. Incorrect decisions may lead to:

- Financial losses due to risky loan approvals
- Customer dissatisfaction from incorrect rejections
- Lack of transparency in traditional ML models

This project addresses these challenges by developing an **interpretable and explainable credit risk prediction system**.

---

## Dataset
The project uses the **German Credit Dataset**, which contains applicant information such as:

- Age
- Gender
- Job
- Housing Status
- Saving Account Balance
- Checking Account Balance
- Credit Amount
- Loan Duration
- Loan Purpose

**Target Variable:**  
- Credit Risk (**Good / Bad**)

---

## Technologies Used

### Programming Language
- Python

### Libraries & Frameworks
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- SHAP
- LIME
- Matplotlib
- Seaborn

---

## Machine Learning Models Used
The following models were trained and compared:

- Logistic Regression
- Naive Bayes
- Support Vector Machine (SVM)
- Random Forest
- XGBoost

Among all models, **XGBoost achieved the best performance** based on evaluation metrics.

---

## Project Workflow

1. Data Collection & Preprocessing  
2. Missing Value Handling  
3. Feature Encoding  
4. Train-Test Split (80:20)  
5. Model Training & Evaluation  
6. Explainability using SHAP & LIME  
7. Fairness Analysis  
8. Counterfactual Explanations  

---

## Key Features

### Explainable AI (XAI)
Implemented **SHAP** for global feature importance analysis and **LIME** for local prediction explanations.

### Fairness Analysis
Evaluated model fairness across demographic groups to ensure ethical decision-making.

### Counterfactual Explanations
Provides actionable suggestions for improving loan approval chances.

### Real-Time Prediction
Supports prediction for new applicants with probability score and explanation.

---

## Results
- Compared multiple ML classification models
- Selected **XGBoost** as the best-performing model
- Improved transparency using explainable AI techniques
- Enhanced trust and fairness in financial decision-making

---

## Future Improvements
- Deploy using Flask / Streamlit
- Add real-time dashboard
- Improve fairness auditing
- Integrate cloud deployment

---

## Author
**Bevara Neeraj Kumar**  

GitHub: https://github.com/Neeraj8688

LinkedIn: https://www.linkedin.com/in/bevara-neeraj-kumar8008

