# Customer Churn Prediction using Random Forest

## Overview
Customer churn occurs when customers stop using a company's product or service. Predicting churn helps businesses identify customers who are likely to leave so that proactive retention strategies can be applied.

This project implements a **Machine Learning model using the Random Forest algorithm** to predict whether a customer will churn based on historical customer data.

---

## Project Objective
The objective of this project is to:

- Analyze customer data
- Identify patterns related to churn behavior
- Train a **Random Forest classifier**
- Predict whether a customer will churn or stay

Customer churn prediction helps businesses improve **customer retention and reduce revenue loss**.

---

## Machine Learning Model

The project uses the following model:

**Random Forest Classifier**

Random Forest is an ensemble learning algorithm that builds multiple decision trees and combines their outputs to improve prediction accuracy and reduce overfitting.

---

## Tech Stack

**Language**
- Python

**Libraries**
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

---

## Project Workflow

1. Data Loading  
2. Data Preprocessing  
3. Feature Selection  
4. Train-Test Split  
5. Model Training using **Random Forest**  
6. Model Evaluation  
7. Churn Prediction

---
## Dataset

The dataset used in this project is **Telco Customer Churn Dataset**, which contains customer information such as:

- Customer demographics
- Account information
- Services subscribed
- Monthly charges
- Contract type
- Churn status

The dataset file included in the repository:
**Telco_customer_churn.xlsx**

## Repository Structure

```
Customer-Churn-Prediction-Using-Machine-Learning
│
├── main.ipynb
├── Telco_customer_churn.xlsx
└── README.md
```

---

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/shivenbansal91/Customer-Churn-Prediction-Using-Machine-Learning-.git
```

### 2. Navigate to the project directory

```bash
cd Customer-Churn-Prediction-Using-Machine-Learning-
```
### 3. Install dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### 4. Open the notebook

```bash
jupyter notebook
```

Open `main.ipynb` and run all cells sequentially to reproduce the results.

---

## Evaluation Metrics

The model performance is evaluated using:

- Accuracy
- Confusion Matrix
- Classification Report

## Results

The Random Forest model was trained on the Telco Customer Churn dataset and evaluated on a held-out test set using multiple classification metrics.

### Model Performance

| Metric | Score |
|------|------|
| Accuracy | **90.84%** |
| Precision | **76.57%** |
| Recall | **94.39%** |
| F1 Score | **84.55%** |
| ROC-AUC | **96.50%** |

These results indicate that the model performs strongly in identifying customers who are likely to churn.

- **Accuracy (90.84%)** shows that the model correctly predicts the majority of customer outcomes.
- **High Recall (94.39%)** indicates the model successfully identifies most churned customers.
- **Precision (76.57%)** shows that a large portion of predicted churn cases are correct.
- **F1 Score (84.55%)** provides a balanced measure between precision and recall.
- **ROC-AUC (96.50%)** demonstrates excellent ability of the model to distinguish between churn and non-churn customers.

### Classification Report

| Class | Precision | Recall | F1 Score | Support |
|------|------|------|------|------|
| Non-Churn (0) | 0.98 | 0.90 | 0.93 | 1035 |
| Churn (1) | 0.77 | 0.94 | 0.85 | 374 |

Overall Accuracy: **0.91** (1409 samples)

### Confusion Matrix

| | Predicted No | Predicted Yes |
|---|---|---|
| **Actual No** | 927 | 108 |
| **Actual Yes** | 21 | 353 |

Where:

- **True Negatives (927):** Correctly predicted non-churn customers  
- **True Positives (353):** Correctly predicted churn customers  
- **False Positives (108):** Non-churn customers incorrectly predicted as churn  
- **False Negatives (21):** Churn customers incorrectly predicted as non-churn  

### ROC Curve

The ROC curve illustrates the trade-off between the **True Positive Rate** and **False Positive Rate** across different thresholds.  
The model achieved an **ROC-AUC score of 96.50%**, indicating excellent capability in distinguishing churned customers from retained customers.
