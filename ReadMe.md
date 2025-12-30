# Employee Attrition Prediction

Machine Learning classification project to predict employee attrition
(whether an employee has left the company) based on demographic,
organizational, and employment-related data.

This project is part of a learning roadmap toward becoming an
AI / Machine Learning Engineer and focuses on understanding
the end-to-end Machine Learning workflow using scikit-learn.

---

## 📌 Problem Statement

Employee attrition can significantly impact organizations through
increased recruitment costs, loss of knowledge, and reduced productivity.
This project aims to classify employee attrition using historical HR data
to better understand factors related to employee termination.

---

## 🧰 Tech Stack
- Python
- Pandas
- NumPy
- scikit-learn

---

## 📊 Dataset

The dataset contains employee-related information such as:
- City
- Department
- Job Title
- Business Unit
- Gender
- Termination Reason
- Termination Type
- Employment Status (target variable)

The target variable is:
- **STATUS** (active / terminated)

---

## 🛠 Machine Learning Workflow
1. Load dataset from CSV
2. Data cleaning and missing value handling
3. Feature selection and column removal
4. Encoding categorical features
5. Feature and label separation
6. Train-test split
7. Model training
8. Model evaluation

---

## 🤖 Model
- Decision Tree Classifier

---

## 📈 Result
- Evaluation Metric: Accuracy
- Accuracy on test data: **100%**

> ⚠️ **Important Note:**  
> The high accuracy is likely influenced by **data leakage**, as some features
(such as termination reason and termination type) are highly correlated with
the target variable.  
>  
> This project is intended to demonstrate the Machine Learning workflow
rather than to build a production-ready predictive model.

---

