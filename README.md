# Olist E-Commerce Customer Satisfaction Analysis and Prediction

## Project Overview

This project focuses on analysing customer satisfaction in the Brazilian e-commerce marketplace Olist and developing machine learning models to identify orders that may be associated with customer dissatisfaction.

The project combines data cleaning, exploratory data analysis (EDA), feature engineering, machine learning, model evaluation, explainability and Power BI dashboard development to generate actionable business insights.

## Business Problem

Customer satisfaction is an important factor in e-commerce business performance. Delayed deliveries, order processing issues and other operational factors may influence customer experiences.

## Project Objectives:

- Understand the factors associated with customer satisfaction.

- Analyse customer reviews and delivery performance.

- Identify patterns in satisfied and dissatisfied orders.

- Build machine learning models to predict potential customer dissatisfaction.

- Present insights through interactive Power BI dashboards.

- Recommend business actions to improve customer experience.

## Tools and Technologies

| Category | Tools |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Big Data / Data Processing | PySpark |
| Machine Learning | Scikit-learn, LightGBM, XGBoost |
| Model Explainability | SHAP, LIME |
| Business Intelligence | Microsoft Power BI |
| Reporting | Jupyter Notebook, PowerPoint, PDF |

# Project Workflow

### 1. Data Cleaning and Preparation

- Combined multiple related Olist datasets.

- Handled missing values and duplicate records.

- Performed data type conversions.

- Prepared an order-level dataset for analysis.

- Created relevant features for customer satisfaction analysis.

### 2. Exploratory Data Analysis (EDA)

- Analysed customer review scores.

- Examined delivery performance and delays.

- Studied order processing and delivery timelines.

- Identified patterns associated with customer satisfaction.

- Explored differences between satisfied and dissatisfied orders.

### 3. Feature Engineering

Created additional features, including:

- Delivery delay

- Actual delivery time

- Order processing time

- Freight cost ratio

- Order timing features

### 4. Machine Learning and Prediction

Developed and evaluated the following classification models:

- Logistic Regression

- Random Forest

- LightGBM

- XGBoost

Model evaluation included accuracy, macro F1-score, ROC-AUC and recall for dissatisfied customers.

Model explainability techniques such as SHAP and LIME were also explored to understand model predictions.

### 5. Power BI Dashboards

 Developed two separate Power BI dashboards:

## Dashboard 1: Customer Satisfaction Analysis

- Customer satisfaction for on-time and late deliveries.

- Monthly customer satisfaction trends.

- Satisfaction patterns across Brazilian states.

- Product categories with lower customer satisfaction.

 ![Customer Satisfaction Dashboard](Customer_Satisfaction_Dashboard.png)

## Dashboard 2: Customer Dissatisfaction Prediction

- Orders flagged for potential dissatisfaction.

- Predicted satisfaction outcomes.

- Risk classification and dissatisfaction probability.

![Customer Dissatisfaction Prediction Dashboard](Customer_Dissatisfaction_Prediction.png)

## Key Findings

- Approximately 78.93% of the analysed orders were classified as satisfied, while 21.07% were classified as dissatisfied.

- Customer satisfaction was approximately 83% for orders delivered on time or early, compared with approximately 35% for late deliveries.

- Delivery performance showed a strong association with customer satisfaction.

- The analysis identified product categories with comparatively lower satisfaction levels.

- These findings represent observed associations and should not be interpreted as proof of causation.

## Model Evaluation

Several classification models were evaluated using multiple performance metrics.

The initial Logistic Regression model achieved:

- Accuracy: 74.22%

- Macro F1-score: 64.25%

- ROC-AUC: 71.27%

- Recall for dissatisfied customers: 50.83%

The models showed different trade-offs between overall performance and identifying dissatisfied customers.

The tuned LightGBM model did not outperform the initial Logistic Regression model on the test ROC-AUC metric. Further validation and optimisation would be required before deployment.

## Business Recommendations

Based on the analysis, the following actions are recommended:

- Monitor delayed orders and identify delivery bottlenecks.

- Improve coordination with sellers and logistics partners.

- Prioritise proactive customer support for potentially dissatisfied orders.

- Monitor product categories with lower customer satisfaction.

- Track customer satisfaction and delivery performance through regular dashboards.

- Use prediction outputs as decision-support signals rather than definitive customer assessments.

## Project Files

| File | Description |
|---|---|
| data_cleaning.ipynb | Data cleaning and preparation |
| eda_and_baseline_model.ipynb | Exploratory analysis and baseline modelling |
| model_comparison_and_optimisation.ipynb | Model comparison and optimisation |
| Customer_Satisfaction_Analysis.pbix | Customer satisfaction Power BI dashboard |
| Customer_Dissatisfaction_Prediction.pbix | Customer dissatisfaction prediction dashboard |
| Customer_Satisfaction_Dashboard_Report.pdf | Dashboard report |
| Olist_Capstone_Final_Report.pdf | Final project report |
| Olist_Capstone_Management_Presentation.pptx | Management presentation |

## Project Outcome

This capstone project provided practical experience in end-to-end data analytics, from data preparation and exploratory analysis to predictive modelling, dashboard development and business recommendations.

It demonstrates the application of data science and business intelligence techniques to an e-commerce customer satisfaction problem.

## Disclaimer

This project is developed for educational and portfolio purposes. Machine learning predictions are not guaranteed outcomes and should be independently validated before being used in business decisions.
