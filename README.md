# 🧠 Alzheimer’s Disease Prediction using Explainable AI

## 📌 Executive Summary
This project develops a machine learning solution to predict Alzheimer's Disease based on health and lifestyle data. 
Given the medical context, the model is optimized for **Recall** to minimize missed diagnoses (False Negatives).

**Key Achievements:**
- **Recall:** 93% (Identified 141 out of 152 positive cases in the test set).
- **Precision:** 93% (Low false alarm rate).
- **Explainability:** Used SHAP values to interpret model decisions for clinical trust.

## 📊 Key Results

### Confusion Matrix
The model demonstrates exceptional ability to distinguish between healthy and affected patients on unseen data.

![Confusion Matrix](images/confussion_matrix.png) 

### Feature Importance (SHAP)
Analysis reveals that **Functional Assessment** and **ADL (Activities of Daily Living)** are the strongest predictors of the disease, outweighing physiological factors like cholesterol in this dataset.

![SHAP Summary](images/shap.png)

## 🛠️ Methodology
1.  **Data Preprocessing:** Handling class imbalance (65/35 split).
2.  **Feature Engineering:** Created `Cognitive_Sum` and `Lifestyle_Score` features based on domain knowledge.
3.  **Validation:** Stratified K-Fold Cross-Validation to prevent data leakage.
4.  **Modeling:** XGBoost Classifier tuned with **Optuna** (Bayesian Optimization).
5.  **Interpretation:** SHAP (SHapley Additive exPlanations).

## 🚀 How to Run
1. Clone the repository:
   git clone https://github.com/YOUR_USERNAME/Alzheimer-Disease-Prediction-XAI.git
