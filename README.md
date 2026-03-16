# End-to-End Machine Learning Pipeline for Customer Churn Prediction

## Internship Task

**AI/ML Engineering Internship – DevelopersHub Corporation**

This project was completed as part of the **Advanced Internship Tasks**, focusing on building a **production-ready machine learning pipeline** using Scikit-learn.

---

# Objective

The objective of this project is to build an **end-to-end machine learning pipeline** to predict customer churn using the Telco Customer Churn dataset.

Customer churn prediction helps companies identify customers who are likely to stop using their services. By predicting churn in advance, organizations can take preventive actions to improve customer retention.

---

# Dataset

The dataset used in this project is the **Telco Customer Churn Dataset**, which contains information about telecom customers including:

* Customer demographics
* Account information
* Services subscribed
* Monthly and total charges
* Customer churn status

**Target Variable:**
Churn (Yes / No)

---

# Methodology / Approach

## 1. Data Loading

The dataset was loaded using the Pandas library and explored to understand its structure, features, and data types.

## 2. Data Cleaning

Data preprocessing included:

* Removing unnecessary columns such as `customerID`
* Converting the `TotalCharges` column to numeric format
* Handling missing values

## 3. Feature Selection

The dataset was divided into:

* **Feature variables (X)**
* **Target variable (y)**

## 4. Train-Test Split

The dataset was split into training and testing sets to evaluate model performance.

## 5. Data Preprocessing Pipeline

A **Scikit-learn preprocessing pipeline** was created using:

* **StandardScaler** for numerical features
* **OneHotEncoder** for categorical features
* **ColumnTransformer** to combine preprocessing steps

## 6. Machine Learning Pipeline

A complete **machine learning pipeline** was built using Scikit-learn's Pipeline API.
The pipeline integrates preprocessing and model training in a single workflow.

## 7. Model Training

Two machine learning models were trained:

* Logistic Regression
* Random Forest Classifier

## 8. Hyperparameter Tuning

GridSearchCV was used to find the best hyperparameters for the Logistic Regression model, improving overall model performance.

## 9. Model Evaluation

The model was evaluated using the following metrics:

* Accuracy Score
* Classification Report
* Confusion Matrix

These evaluation metrics help measure how well the model predicts customer churn.

## 10. Model Export

The final trained machine learning pipeline was exported using **Joblib**, making it reusable for future predictions and deployment.

---

# Key Results / Observations

* The machine learning pipeline successfully integrates preprocessing and model training into a single workflow.
* Logistic Regression performed effectively for churn classification.
* Hyperparameter tuning using GridSearchCV improved model performance.
* The trained pipeline can be reused without repeating preprocessing steps.
* Exporting the pipeline using Joblib makes it suitable for deployment in real-world applications.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Joblib
* Google Colab

---

# Project Structure

```
task2-customer-churn-ml-pipeline
│
├── Task2_Customer_Churn_ML_Pipeline.ipynb
├── churn_prediction_pipeline.pkl
└── README.md
```

---

# Conclusion

This project demonstrates how to build a **production-ready machine learning pipeline** for customer churn prediction. By integrating preprocessing, model training, and evaluation into a single pipeline, the workflow becomes efficient, reusable, and suitable for real-world machine learning applications.

The project highlights best practices in machine learning development, including structured preprocessing, hyperparameter tuning, model evaluation, and pipeline export for deployment.
