# Sales-Effectiveness

# FicZon Inc. Sales Effectiveness – Lead Quality Prediction

An end-to-end, production-ready Machine Learning system built with Scikit-Learn to automate lead quality categorization (High Potential vs. Low Potential), optimizing sales agent prioritization and improving conversion velocity.

## 📌 Project Overview
FicZon Inc., an IT solution provider, faced declining sales effectiveness due to manual lead quality triage. This project replaces subjective human triage with a robust, data-driven classification pipeline. 

By leveraging advanced feature engineering, systematic data validation, and optimized classification models, this system automatically identifies high-potential leads at the point of ingestion.

## 🚀 Key Features
- **Robust Data Cleaning**: Automatically handles corrupted email placeholders (e.g., `#VALUE!`), masks invalid mobile formats (e.g., `XXXXXXX`), and parses non-standard date-time strings.
- **Data Leakage Mitigation**: Implements isolated Scikit-Learn pipelines (`ColumnTransformer`, `SimpleImputer`, `OneHotEncoder`, `StandardScaler`) fitted exclusively on the training partition to ensure zero temporal or feature leakage.
- **Dynamic Model Selection**: Benchmarks multiple algorithms (Logistic Regression, Decision Trees, Random Forests, Gradient Boosting, Extra Trees) and dynamically deploys the model with the best balanced performance.
- **Production-Ready Wrapper**: Features a highly resilient `predict_lead(data)` function that gracefully processes new incoming data containing missing columns, missing values, or unseen categorical classes.
- **Deployment-Ready Artifact**: Serializes the final pipeline to disk as `ficzon_lead_category_model.pkl` with verify-on-load integrity testing.

## 📊 Model Performance Summary
All models were evaluated using Stratified 5-Fold Cross-Validation on the training set and assessed against a holdout test set:

| Model | Test Accuracy | Test Precision | Test Recall (Sensitivity) | Test F1-Score | Test ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression (Selected)** | **71.25%** | **59.89%** | **75.96%** | **0.6698** | **0.8100** | **0.7234** |
| **Random Forest (Tuned)** | 69.97% | 58.01% | 78.77% | 0.6682 | 0.8052 | 0.7136 |
| **Gradient Boosting** | 74.61% | 71.88% | 55.61% | 0.6271 | 0.8195 | 0.7317 |
| **Extra Trees** | 70.98% | 63.50% | 57.37% | 0.6028 | 0.7600 | 0.6354 |
| **Decision Tree** | 67.81% | 58.30% | 56.67% | 0.5747 | 0.6559 | 0.6559 |

*Note: Logistic Regression (optimized with class balancing) was selected as the deployment champion due to its superior capability to capture high-potential opportunities (75.96% Recall).* 

## 🛠️ Project Structure
```bash
├── sales_data.csv                  # Cached raw dataset from MySQL database
├── lead_quality_pipeline.ipynb     # Complete, self-contained development notebook
├── ficzon_lead_category_model.pkl   # Serialized production-ready pipeline artifact
└── README.md                       # Repository documentation
💻 Installation & Usage
1. Prerequisites
Ensure you have the required libraries installed:

pip install pandas numpy scikit-learn joblib matplotlib seaborn mysql-connector-python
2. Performing Predictions on New Data
You can easily use the serialized model to make predictions in Python:

import joblib
import pandas as pd

# Load the serialized pipeline
pipeline = joblib.load('ficzon_lead_category_model.pkl')

# Prepare raw lead data (even with missing or unseen fields!)
new_leads = pd.DataFrame({
    'Created': ['15-11-2018 14:30'],
    'Product_ID': ['15'],
    'Source': ['Website'],
    'Mobile': ['9841234567'],
    'EMAIL': 'prospective_client@domain.corp',
    'Sales_Agent': ['Sales-Agent-4'],
    'Location': ['Bangalore'],
    'Delivery_Mode': ['Mode-1']
})

# Run prediction using the deployable function
from lead_quality_pipeline import predict_lead  # Or copy-paste the predict_lead function
predictions = predict_lead(new_leads)
print(predictions[['Prediction', 'High_Potential_Probability']])
📈 Key Insights & Recommendations
Incentivize Referrals: Leads generated via 'Customer Referral' and 'E-Mail Message' demonstrate near-perfect conversion rates despite lower volume. The business should focus marketing capital on these high-yield channels.
Optimize Agent Load: A significant bottleneck exists where over 55% of leads are assigned to just three agents. Implementing automatic, model-driven lead routing will distribute the workload and reduce lead-to-contact response times.
Form Validation: Since the presence of a valid email/phone represents a critical quality indicator in the classification model, enforcing strict regex validation patterns at the point of web-form ingestion will immediately increase overall lead quality.
