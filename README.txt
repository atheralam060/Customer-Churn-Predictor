# Customer Churn Prediction & Retention Analytics System

## Project Overview

This project was developed as part of the Teyzix Core Data Analyst Internship Task DS-3.

The objective was to build an end-to-end machine learning solution capable of identifying customers who are likely to churn, providing explainable predictions, generating retention-focused call lists, and supporting business decision-making through an interactive dashboard.

The project combines data preprocessing, feature engineering, predictive modeling, explainable AI, customer risk segmentation, and business impact analysis into a complete analytics workflow.
	
---

## Business Problem

Customer churn directly impacts company revenue and customer lifetime value.

The goal of this project is to:

- Predict customers at risk of churn
- Identify key churn drivers
- Prioritize retention efforts
- Generate actionable customer call lists
- Estimate potential revenue saved through churn reduction

---

## Project Workflow

### 1. Data Preparation

- Data cleaning
- Missing value handling
- Data type correction
- Exploratory Data Analysis (EDA)

### 2. Feature Engineering

Created additional predictive features including:

- Total services subscribed
- Service adoption ratio
- Average monthly spend
- Billing inflation
- Customer lifecycle stage
- Customer loyalty indicators
- Risk score calculations
- Customer behavior interaction features

### 3. Machine Learning Models

The following models were trained and compared:

- Logistic Regression
- XGBoost
- LightGBM

Evaluation metrics:

- AUC-ROC
- Precision
- Recall
- F1 Score
- Cross-Validation Performance

### 4. Explainable AI

SHAP (SHapley Additive Explanations) was used to:

- Explain individual predictions
- Identify global churn drivers
- Improve business interpretability

### 5. Customer Risk Segmentation

Customers were segmented into:

- HIGH Risk
- MEDIUM Risk
- LOW Risk

Each segment includes:

- Churn probability
- Churn drivers
- Recommended retention actions

### 6. Weekly Scoring Simulation

A simulated weekly scoring process was implemented to:

- Score customers regularly
- Track churn risk trends
- Monitor segment movement over time

### 7. Dashboard

An interactive Streamlit dashboard was developed to provide:

- KPI overview
- Weekly trend analysis
- Risk segmentation
- Customer drill-down analysis
- SHAP explanations
- Model performance monitoring

---

## Technologies Used

### Programming

- Python

### Data Processing

- Pandas
- NumPy

### Machine Learning

- Scikit-Learn
- XGBoost
- LightGBM

### Explainability

- SHAP

### Visualization

- Plotly
- Streamlit

### Database

- SQLite

---

## Results

The final solution successfully:

- Identified high-risk customers
- Generated actionable retention recommendations
- Explained churn predictions using SHAP
- Produced business-friendly dashboards and reports
- Estimated revenue preservation opportunities through churn reduction

---

## Running the Dashboard

Install dependencies:

```bash
pip install -r requirments.txt 
```

Launch Streamlit:

```bash
streamlit run dashboard/08_dashboard.py
```

---

## Author

Muhammed Ather Alam
