# 💳 Machine Learning Project

## 📌 Introduction

This repository presents a complete machine learning project focused on **Credit Risk Prediction**, where the goal is to identify whether a borrower is likely to default on a loan.

Credit risk assessment is a critical task in the financial industry, helping institutions minimize losses and make informed lending decisions. In this project, multiple machine learning models are applied and compared using customer financial and demographic data.

The project follows a structured pipeline including data preprocessing, exploratory data analysis (EDA), model building, and performance evaluation.

---

## 🎯 Objectives

* Predict whether a customer will default on a loan
* Analyze key factors influencing credit risk
* Compare multiple machine learning models
* Select the most effective model for prediction

---

## 🚀 Project Workflow

### 1. Data Preprocessing

* Handling missing values
* Encoding categorical variables
* Feature scaling for SVM

### 2. Exploratory Data Analysis (EDA)

* Understanding data distribution
* Identifying correlations
* Detecting patterns affecting credit risk

### 3. Model Building

The following models were implemented and compared:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier ⭐ *(Optimized Model)*
* Support Vector Machine (SVM)

---

## 📊 Model Performance

| Model                         | Accuracy    |
| ----------------------------- | ----------- |
| Logistic Regression           | 68.0%       |
| Decision Tree                 | 64.5%       |
| Random Forest (Base)          | 78.5%       |
| SVM                           | 71.0%       |
| **Random Forest (Optimized)** | **79.0%** ✅ |

---

## 🏆 Final Model

The **Random Forest Classifier** was selected as the best-performing model.

### 🔧 Hyperparameters Used:

* `n_estimators = 200`
* `max_depth = 12`
* `min_samples_split = 5`
* `random_state = 42`

### 📈 Performance:

* **Accuracy:** 79%
* **Precision:** 81% (weighted)
* **Recall:** 79%
* **F1-score:** 76%

---

## 📉 Classification Report (Final Model)

```
Class 0 (Non-Default):
Precision: 0.78
Recall:    0.98
F1-score:  0.87

Class 1 (Default):
Precision: 0.88
Recall:    0.35
F1-score:  0.50
```

---

## 📊 Key Insights

* The model performs very well in identifying **non-default customers**
* Detection of **default cases is more challenging** (lower recall)
* Random Forest significantly outperformed other models
* Feature importance analysis helped identify key risk indicators

---

## 📈 Business Impact

* Helps financial institutions reduce default risk
* Supports better decision-making in loan approvals
* Improves credit risk management strategies

---

## 🛠️ Technologies Used

* Python
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 📂 Project Structure

```
├── Credit Risk Prediction.ipynb   # Main notebook with full workflow
├── README.md                     # Project documentation
```

---

## 📌 Conclusion

This project demonstrates how machine learning can be effectively applied to real-world financial problems. By comparing multiple models and optimizing performance, a reliable system for predicting credit risk was developed.

---

## 🔮 Future Improvements

* Hyperparameter tuning using GridSearchCV
* Use advanced models (XGBoost, LightGBM)
* Improve recall for default class (imbalance handling)
* Deploy as a web application (Flask/Streamlit)
* Integrate real-time prediction system
