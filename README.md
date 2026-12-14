# Brain Stroke Risk Prediction using Explainable AI (XAI)
## Overview
This project presents an interpretable machine learning framework for early brain stroke risk prediction using clinical data (5,110 patient records). It addresses severe class imbalance (95.1% non-stroke vs. 4.9% stroke) and missing data challenges using statistical and mathematical techniques.
## Methodology
- **Data Imputation:** K-Nearest Neighbors (KNN) Imputer
- **Class Imbalance Handling:** Synthetic Minority Over-sampling Technique (SMOTE)
- **Models Evaluated:** Logistic Regression, Random Forest, XGBoost
- **Explainability:** SHapley Additive exPlanations (SHAP)
## Key Results
- **Best Model:** Regularized Logistic Regression
- **ROC-AUC Score:** 0.8445
- **Clinical Sensitivity (Recall):** 80% (Detected 40 out of 50 stroke cases)
## Visualizations
![ROC Curve and Confusion Matrix](roc_and_cm.png)
![SHAP Summary Plot](shap_summary.png)
