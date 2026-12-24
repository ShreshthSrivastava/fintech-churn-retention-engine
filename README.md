# Fintech Merchant Churn Prediction & Automated Retention Engine

End-to-end Data Science, Business Analytics, and AI Workflow Automation project for B2B digital payments merchant retention.

## Business Problem
A fintech payments platform faces a **16.1% merchant churn rate**, exposing significant annual GMV and take-rate revenue to risk. Retention teams need:
1. Early warning risk scores per merchant
2. Clear reasons *why* each merchant is at risk
3. Automated outreach to act at scale

## Solution Architecture

```text
Kaggle BankChurners (10,127 rows)
        │
        ▼
[1] Data Prep & Fintech Schema Adaptation (Python/Pandas)
        │
        ▼
[2] EDA, Decile Lift Drivers & Feature Engineering
        │
        ▼
[3] K-Means Segmentation (K=4) → 4 Merchant Personas
        │
        ▼
[4] XGBoost Churn Classifier + SHAP Explainability
        │
        ├──────────────────────────┐
        ▼                          ▼
[5] Power BI Executive Dashboard   [6] Python → n8n Webhook → Groq LLM
    (4 pages, DAX measures)            Personalized Retention Emails