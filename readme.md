# Customer Churn Prediction

## Overview
This project predicts whether a customer is likely to churn using customer account, service, contract, and billing data.

## Business Problem
Customer churn is important because losing customers reduces revenue. The goal is to identify customers who are at risk of leaving so the business can take retention actions.

## Dataset
The dataset contains customer information such as tenure, contract type, internet service, monthly charges, total charges, payment method, and churn status.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## Project Workflow
- Loaded and cleaned the dataset
- Converted TotalCharges to numeric
- Removed missing values and duplicates
- Performed exploratory data analysis
- Encoded categorical variables
- Trained Logistic Regression, Decision Tree, and Random Forest models
- Compared model performance using accuracy, precision, recall, and F1-score
- Selected the best model based on churn recall and F1-score

## Key Insights
- Customers with shorter tenure were more likely to churn.
- Month-to-month contracts showed higher churn.
- Fiber optic internet customers had higher churn.
- Electronic check payment method was associated with higher churn.
- Contract type, tenure, monthly charges, and total charges were important predictors.

## Model Results
The Balanced Logistic Regression model was selected as the final model because it achieved the highest churn recall and best churn F1-score.

| Model | Accuracy | Churn Precision | Churn Recall | Churn F1 |
|---|---:|---:|---:|---:|
| Scaled Logistic Regression | 0.809 | 0.67 | 0.54 | 0.60 |
| Balanced Logistic Regression | 0.743 | 0.51 | 0.776 | 0.615 |
| Decision Tree | 0.785 | 0.63 | 0.46 | 0.53 |
| Random Forest | 0.790 | 0.64 | 0.48 | 0.55 |
| Balanced Random Forest | 0.772 | 0.56 | 0.62 | 0.59 |

## Final Model
Balanced Logistic Regression was chosen because churn recall is important in customer retention. It catches more customers who are likely to leave, even though it creates more false positives.

## How To Run
Install the required libraries:

```bash
pip install -r requirements.txt