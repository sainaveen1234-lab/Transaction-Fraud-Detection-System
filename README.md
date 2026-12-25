# Transaction-Fraud-Detection-System
A machine learning system designed to identify fraudulent credit card and digital transactions in real time while handling extreme class imbalance (~0.17% fraud rate). Compares Logistic Regression, Random Forest, and XGBoost using Precision-Recall AUC and threshold tuning, paired with SHAP explanations and a Streamlit web app for single-transaction
## 📌 Project Overview
Financial fraud datasets are heavily skewed toward legitimate transactions, making standard accuracy misleading. This project builds a complete **Transaction Fraud Detection System** focused on maximizing fraud recall while controlling false positives.

### Key Features
- **Imbalance-Aware Pipeline:** Proper train/test splitting prior to scaling and resampling to prevent data leakage.
- **Model Benchmarking:** Evaluates Logistic Regression, Random Forest, and XGBoost using **PR-AUC**, **F1-Score**, **Precision**, and **Recall** alongside decision-threshold tuning.
- **Explainable AI (SHAP):** Surfaces the top contributing risk factors behind each flagged transaction.
- **Interactive Streamlit App:** Supports real-time single-transaction testing and batch CSV screening with an adjustable risk threshold.
