# 🏥 Healthcare Insurance Premium Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Machine%20Learning-Regression-blue" />
  <img src="https://img.shields.io/badge/XGBoost-Model-green" />
  <img src="https://img.shields.io/badge/Streamlit-App-red" />
  <img src="https://img.shields.io/badge/Python-3.x-yellow" />
</p>

---

## 🔍 Project Overview

Healthcare insurance premiums depend on multiple **demographic, lifestyle, and medical factors**.
This project delivers an **end-to-end machine learning solution** to predict insurance premiums using features like **age, BMI, smoking habits, and medical history**.

✔ Built following a **production-ready ML pipeline**
✔ Includes **error analysis, model segmentation, and deployment**

---

## 🎯 Objective

* Predict **health insurance premiums** with high accuracy
* Identify **key cost-driving factors**
* Deliver a **user-friendly web application** for real-time predictions

---

## 📊 Dataset & Features

Key input variables:

* 🧍 Age
* ⚖ BMI
* 🚬 Smoking Status
* 🏥 Medical History
* 👨‍👩‍👧 Demographic Attributes

Target variable:

* 💰 **Insurance Premium**

---

## 🧠 Machine Learning Workflow

```mermaid
graph LR
A[Data Collection] --> B[Data Cleaning]
B --> C[EDA]
C --> D[Feature Engineering]
D --> E[Model Training]
E --> F[Hyperparameter Tuning]
F --> G[Error Analysis]
G --> H[Model Segmentation]
H --> I[Streamlit Deployment]
```

---

## 🛠 Tech Stack

| Category      | Tools                 |
| ------------- | --------------------- |
| Language      | Python                |
| Data Analysis | pandas, numpy         |
| ML Models     | scikit-learn, XGBoost |
| Model Saving  | joblib                |
| Web App       | Streamlit             |

---

## 📦 Libraries Used

```txt
pandas==2.3.3
numpy==2.3.5
streamlit==1.52.1
joblib==1.5.2
scikit-learn==1.7.2
xgboost==3.1.2
```

---

## 📈 Model Performance

* ✔ Optimized using **XGBoost Regressor**
* ✔ Evaluated using **MAE, RMSE, R²**
* ✔ Low residual variance after tuning
* ✔ Strong performance across customer segments

---

## 🔍 Error Analysis & Model Segmentation

* Analyzed residual patterns across:

  * Smokers vs Non-Smokers
  * Age groups
  * BMI categories
* Improved **trust, fairness, and interpretability**

---

## 🚀 Streamlit Web Application

✨ Features:

* Interactive input form
* Real-time premium prediction
* Fast and lightweight UI

## 💡 Key Insights

* Smoking status is the **strongest premium driver**
* Feature engineering significantly improves model accuracy
* Segmentation reveals hidden prediction biases
* End-to-end ML deployment bridges theory and real-world use
