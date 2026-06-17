# 🩺 Breast Cancer Diagnostic System: Machine Learning Model Comparison

An end-to-end machine learning project comparing four supervised learning algorithms for breast cancer diagnosis using the Wisconsin Breast Cancer Dataset.

The project focuses on building an interpretable and reproducible ML pipeline while emphasizing **clinical evaluation metrics** beyond overall accuracy. Special attention is given to **malignancy recall (sensitivity)**, false negatives, ROC/AUC analysis, and deployment considerations for healthcare environments.

---

## Project Overview

Early detection of breast cancer is one of the most important factors affecting patient survival.

This project evaluates multiple machine learning models capable of classifying tumors as:

- 🔴 Malignant
- 🟢 Benign

Rather than selecting the model with the highest accuracy alone, the analysis prioritizes **medical safety**, where failing to detect cancer (False Negatives) represents the highest clinical risk.

---

## Objectives

- Build a complete supervised machine learning pipeline.
- Compare multiple classification algorithms under identical conditions.
- Evaluate performance using clinically meaningful metrics.
- Analyze model interpretability and feature importance.
- Simulate real-world deployment scenarios based on hospital requirements.

---

## Dataset

**Wisconsin Breast Cancer Diagnostic Dataset**

- **Samples:** 569 patients
- **Features:** 30 numerical predictors
- **Target:** Binary diagnosis
  - Malignant
  - Benign

Dataset available through **scikit-learn**.

---

## Machine Learning Pipeline

The project follows a complete ML workflow:

1. Dataset loading
2. Data exploration
3. Train / Validation / Test split (70% / 15% / 15%)
4. Feature scaling (when required)
5. Model training
6. Hyperparameter selection
7. Validation
8. Model comparison
9. Final testing
10. Deployment scenario simulation

---

## Models Compared

- K-Nearest Neighbors (KNN)
- Logistic Regression
- Decision Tree
- Random Forest

Each algorithm is evaluated under the same train/validation/test partition for fair comparison.

---

## Feature Engineering

Different preprocessing strategies were applied depending on the algorithm.

### Standardization

Applied to:

- KNN
- Logistic Regression

using:

```
StandardScaler
```

Tree-based algorithms were intentionally trained on raw features since they are scale invariant.

---

## Evaluation Metrics

Instead of relying only on accuracy, the project evaluates:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- Malignancy Recall (Sensitivity)
- False Negative Analysis
- ROC Curve
- Area Under the Curve (AUC)

Special emphasis is placed on minimizing **False Negatives**, since missing a malignant tumor has the highest clinical cost.

---

## Model Interpretability

The project includes:

- Decision Tree visualization
- Feature importance ranking
- Random Forest consensus importance

allowing medical interpretation of the variables contributing most to diagnosis.

---

## Deployment Scenario Simulation

The project evaluates whether each model satisfies different healthcare environments.

### Rural Hospital

Requirements:

- High overall accuracy
- Moderate recall

### Oncology Center

Requirements:

- Extremely high malignancy recall
- Near-zero tolerance for missed cancers

### Emergency Triage

Requirements:

- Fast screening
- High sensitivity
- Good overall performance

This demonstrates that model selection depends on operational constraints rather than a single metric.

---

## Key Results

Major findings include:

- All models achieved strong predictive performance.
- Logistic Regression obtained the best balance between accuracy and malignancy detection.
- Random Forest produced excellent validation performance and stable feature importance.
- Decision Trees offered the highest interpretability.
- Accuracy alone is insufficient in medical AI applications.

The study highlights why recall should often take priority over accuracy in healthcare.

---

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## Repository Structure

```
├── Breast_Cancer_ML.ipynb
├── README.md
└── images/
```

---

## Skills Demonstrated

- Machine Learning
- Supervised Classification
- Model Comparison
- Data Preprocessing
- Feature Scaling
- Hyperparameter Tuning
- Statistical Evaluation
- ROC/AUC Analysis
- Confusion Matrix Interpretation
- Model Explainability
- Clinical AI Evaluation
- Data Visualization

---

## Future Improvements

Potential extensions include:

- Cross-validation
- Hyperparameter optimization with GridSearchCV
- Probability calibration
- Class imbalance experiments
- Explainability with SHAP values
- Model deployment using FastAPI
- Interactive dashboard with Streamlit

---

## Author

**Manuel Emilio Arias**

Data Analyst | Machine Learning | Data Science

- Portfolio: **manuelarias.dev**
- GitHub: **github.com/emilioarias-dev**
- LinkedIn: **linkedin.com/in/manuel-emilio-arias-7b7118344**
