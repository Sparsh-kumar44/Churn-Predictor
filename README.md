# Customer Churn Prediction

A machine learning project that predicts whether a telecom customer is likely to churn based on demographic, account, and service usage information.

## Overview

Customer churn is one of the biggest challenges for subscription-based businesses. This project builds a machine learning pipeline using the IBM Telco Customer Churn dataset to identify customers who are likely to leave the service.

The project includes data preprocessing, feature engineering, model training, evaluation, and performance comparison across multiple machine learning algorithms.

---

## Features

- Data preprocessing and cleaning
- Missing value handling
- Categorical feature encoding
- Feature scaling
- Model training and comparison
- Performance evaluation using multiple metrics
- Confusion Matrix visualization
- ROC Curve analysis

---

## Dataset

- IBM Telco Customer Churn Dataset

Dataset contains customer information including:

- Demographics
- Services subscribed
- Contract information
- Monthly charges
- Total charges
- Churn status

---

## Machine Learning Workflow

1. Data Cleaning
2. Exploratory Data Analysis
3. Feature Engineering
4. Data Preprocessing
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Performance Comparison

---

## Models Used

- Logistic Regression
- Decision Tree
- Random Forest

Random Forest achieved the best overall performance and was selected as the final model.

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix

---

## Tech Stack

- Python
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Repository Structure

```
Customer-Churn-Prediction/
│
├── Customer_Churn.ipynb
├── churn.csv
├── requirements.txt
├── README.md
└── images/
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/Sparsh-kumar44/Churn-Predictor.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

## Results

The trained Random Forest classifier successfully identifies customers with a high likelihood of churn, providing a useful tool for customer retention strategies.

---

## Future Improvements

- Hyperparameter tuning
- XGBoost and LightGBM implementation
- Model deployment using Flask/FastAPI
- Interactive Streamlit dashboard
- SHAP Explainability

---

## Author

**Sparsh Kumar**

- GitHub: https://github.com/Sparsh-kumar44
- LinkedIn: https://www.linkedin.com/in/sparsh-kumar-472052367/
