# Machine Learning Assignment – Inverter Dataset Analysis

## 📌 Overview

This repository contains the complete solution to a Machine Learning assignment based on the **Inverter Dataset** from Kaggle. The project demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature selection, supervised learning, unsupervised learning, model evaluation, and performance comparison.

The implementation is developed using **Python** and the **Scikit-learn** machine learning library in a Jupyter Notebook environment.

---

## 📂 Dataset

**Dataset:** Inverter Data Set

**Source:** https://www.kaggle.com/datasets/stender/inverter-data-set

### Dataset Summary

* Numerical dataset
* Multi-output regression problem
* No categorical features
* Includes inverter operating parameters and output voltages

---

## 🚀 Project Workflow

### 1. Data Understanding

* Dataset overview
* Shape and dimensions
* Feature analysis
* Missing value analysis
* Data type inspection

### 2. Data Preprocessing

* Missing value imputation using `SimpleImputer`
* Feature scaling using `StandardScaler`
* Preprocessing pipeline with `Pipeline` and `ColumnTransformer`
* Train-test split (80:20)

### 3. Exploratory Data Analysis (EDA)

* Statistical summary
* Correlation analysis
* Feature relationship visualization
* Distribution analysis

### 4. Feature Selection

* Separation of input features and target variables
* Justification for selected features

### 5. Supervised Learning

Implemented regression models:

* Linear Regression
* K-Nearest Neighbors (KNN) Regression

### 6. Unsupervised Learning

Implemented:

* K-Means Clustering

Evaluation:

* Silhouette Score

### 7. Model Evaluation

Regression metrics:

* R² Score
* RMSE
* MAE

Clustering metric:

* Silhouette Score

---

## 📊 Results

### Supervised Learning

| Model             |    Test R² |       RMSE |        MAE |
| ----------------- | ---------: | ---------: | ---------: |
| Linear Regression | **0.9976** | **5.6076** | **4.6743** |
| KNN Regression    |     0.9870 |    13.0349 |     7.3115 |

**Best Model:** Linear Regression

### Unsupervised Learning

* Algorithm: K-Means Clustering
* Number of Clusters: 3
* Silhouette Score: **0.2449**

---

## 📈 Conclusion

The **Linear Regression** model achieved the best performance with the highest R² score and the lowest prediction errors (RMSE and MAE), indicating that the dataset exhibits a strong linear relationship between the input features and target variables.

K-Means clustering successfully grouped similar operating conditions but achieved a relatively low Silhouette Score, indicating weak-to-moderate cluster separation. Since the dataset contains labeled target variables, the supervised approach is more suitable than the unsupervised approach for accurate prediction.

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📁 Repository Structure

```text
├── Machine_Learning_Assignment.ipynb
├── README.md
└── dataset/
    └── inverter_dataset.csv
```

---

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering and selection
* Regression modeling
* Unsupervised learning
* Model evaluation and comparison
* Building end-to-end machine learning pipelines using Scikit-learn

---

## 👨‍💻 Author

**S M Anik Hasan**

Undergraduate Student
Department of Electrical and Electronic Engineering (ETE)
Rajshahi University of Engineering & Technology (RUET)

---

## ⭐ Acknowledgements

This project was completed as part of a Machine Learning coursework using the publicly available Inverter Dataset from Kaggle.
