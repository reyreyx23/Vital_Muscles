# 💪 Vital Muscles
### Explainable and Uncertainty-Aware Machine Learning for Non-Invasive Sarcopenia Screening

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-red?style=for-the-badge)
![SHAP](https://img.shields.io/badge/Explainable%20AI-SHAP-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-success?style=for-the-badge)

---

## 📖 Overview

**Vital Muscles** is an Explainable Artificial Intelligence (XAI) project developed for the **early detection of sarcopenia**, an age-related skeletal muscle disorder associated with reduced muscle mass, strength, and physical performance.

Unlike conventional diagnostic approaches requiring **Dual-Energy X-ray Absorptiometry (DXA)**, this project predicts sarcopenia risk using **non-invasive demographic, lifestyle, dietary, and anthropometric data**, making screening more accessible and cost-effective.

The project emphasizes **clinical interpretability**, **model transparency**, and **prediction reliability** through Explainable AI and uncertainty-aware machine learning techniques.

---

# 🎯 Objectives

- Develop an accurate machine learning model for sarcopenia screening.
- Eliminate dependency on expensive imaging techniques.
- Improve clinical interpretability using Explainable AI.
- Quantify prediction confidence using uncertainty estimation.
- Build a reproducible and leakage-safe machine learning pipeline.

---

# 🩺 Problem Statement

Sarcopenia affects millions of older adults worldwide but often remains undiagnosed due to the high cost and limited availability of imaging-based diagnostic methods.

This project proposes a scalable, AI-driven screening framework that can estimate sarcopenia risk using routinely available health information.

---

# 📊 Dataset

**Source:** National Health and Nutrition Examination Survey (**NHANES**)

- Development: NHANES 2017–2018
- External Validation: NHANES 2013–2014, NHANES 2015–2016

---

# 🧬 Features Used

- Age
- Sex
- Height
- Body Mass Index (BMI)
- Protein Intake
- Fat Intake
- Carbohydrate Intake
- Iron Intake
- Calcium Intake
- Vigorous Physical Activity

---

# ⚙️ Machine Learning Pipeline

```text
Data Collection
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Class Imbalance Handling (SMOTE)
        │
        ▼
Feature Scaling
        │
        ▼
Model Training
        │
        ▼
Hyperparameter Tuning
        │
        ▼
Model Evaluation
        │
        ▼
SHAP Explainability
        │
        ▼
Conformal Prediction
        │
        ▼
External Validation
```

---

# 🤖 Models Evaluated

- Logistic Regression ✅
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

**Best Performing Model:** Multinomial Logistic Regression

---

# 🧠 Explainable AI

This project uses **SHAP (SHapley Additive exPlanations)** to improve model transparency through global and local feature importance analysis.

---

# 📈 Results

- Accurate prediction of sarcopenia risk
- Explainable model outputs
- External validation across independent cohorts
- Reliable uncertainty estimation
- Clinically interpretable predictions

---

# 📂 Repository Structure

```text
Vital_Muscles/
├── paper_figures/
├── VitalMuscles_Full_Pipeline_GPU.ipynb
├── clean_df.csv
├── clean_norm_df.csv
├── external_validation_summary.csv
├── Summer_Internship_Report.docx
├── README.md
└── .gitignore
```

---

# 💻 Technologies

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- SHAP
- Matplotlib
- Jupyter Notebook

---

# 🚀 Future Work

- Web application
- Mobile health application
- Clinical dashboard
- API deployment
- Deep learning models

---

# 👩‍💻 Author

**Riya James**

B.Tech Bioengineering  
D Y Patil International University, Pune

**Research Interests**
- Artificial Intelligence in Healthcare
- Explainable AI
- Biomedical Data Science
- Machine Learning
- Digital Health

---

# 🤝 Contributions

Contributions and feedback are welcome. If you find this project useful, consider giving it a ⭐ on GitHub.

---

# 📜 License

This project is licensed under the **MIT License**.
