
# End-to-End ML Pipeline for Customer Churn Prediction

## 📌 Project Overview

This project was developed as part of the **DevelopersHub Corporation AI/ML Engineering Advanced Internship – Task 2**.

The objective is to build a reusable and production-ready machine learning pipeline that predicts whether a telecom customer is likely to churn. The project demonstrates data preprocessing, model training, hyperparameter tuning, evaluation, and model serialization using Scikit-learn.

---

## 🎯 Objective

The main goal of this project is to:

- Predict customer churn using machine learning.
- Build an end-to-end ML pipeline using Scikit-learn's Pipeline API.
- Automate data preprocessing and model training.
- Optimize model performance using GridSearchCV.
- Save the trained pipeline for future predictions.

---

## 📂 Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains customer demographic information, account details, services subscribed, and whether the customer has churned.

**Target Variable:**

- `Churn`
  - Yes = Customer left the company
  - No = Customer stayed

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## ⚙️ Project Workflow

### 1. Data Loading

- Loaded the Telco Customer Churn dataset.
- Explored dataset structure and data types.

### 2. Data Preprocessing

- Removed unnecessary columns (`customerID`).
- Converted `TotalCharges` to numeric format.
- Handled missing values using `SimpleImputer`.
- Encoded categorical variables using `OneHotEncoder`.
- Standardized numerical features using `StandardScaler`.

### 3. Pipeline Construction

Implemented an end-to-end preprocessing pipeline using:

- Pipeline
- ColumnTransformer

This ensures preprocessing is automatically applied during training and prediction.

### 4. Model Training

The following classification models were trained:

- Logistic Regression
- Random Forest Classifier

### 5. Hyperparameter Tuning

Optimized the Random Forest model using **GridSearchCV** to find the best combination of parameters.

### 6. Model Evaluation

Performance was evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

### 7. Model Export

The best-performing model pipeline was saved using Joblib for future use.

---

## 📊 Evaluation Metrics

The project uses the following evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 📁 Project Structure

```
Task-2-End-to-End-ML-Pipeline/
│
├── Task2_End_to_End_ML_Pipeline.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── customer_churn_pipeline.pkl
├── README.md
└── images/
    └── confusion_matrix.png
```

---

## 💾 Saved Model

The trained pipeline is saved as:

```
customer_churn_pipeline.pkl
```

This model can be loaded later without retraining.

Example:

```python
import joblib

model = joblib.load("customer_churn_pipeline.pkl")
prediction = model.predict(new_data)
```

---

## 🚀 Key Features

- End-to-End Machine Learning Pipeline
- Automatic Data Preprocessing
- Feature Scaling
- One-Hot Encoding
- Logistic Regression
- Random Forest Classifier
- Hyperparameter Tuning with GridSearchCV
- Model Serialization using Joblib
- Production-Ready Workflow

---

## 📈 Results

- Successfully built a reusable machine learning pipeline.
- Compared Logistic Regression and Random Forest models.
- Improved model performance using GridSearchCV.
- Exported the trained model for deployment and future predictions.

---

## 🎓 Internship Task

**DevelopersHub Corporation**

**AI/ML Engineering Advanced Internship**

**Task 2: End-to-End ML Pipeline with Scikit-learn Pipeline API**

---

## 👨‍💻 Author

**Gule Sakeena**

AI/ML Engineering Intern

DevelopersHub Corporation
