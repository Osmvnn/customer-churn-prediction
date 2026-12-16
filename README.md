# Customer Churn Prediction

Predicting which telecom customers are likely to leave, and what drives them to leave, using Python, SQL and Power BI.

## Results at a Glance
- **26.5% of 7,043 customers churned.** The final model (Balanced Logistic Regression) catches **77.6% of churning customers** (churn recall), compared with 54% for the standard model.
- **Biggest churn drivers:** short tenure, month-to-month contracts, fiber optic internet and electronic check payments.
- **Strongest retention factors:** long tenure, one- and two-year contracts, and online security.

## Business Recommendations
1. **Move month-to-month customers to longer contracts.** They churn at 42.7%, compared with 11.3% on one-year and 2.8% on two-year contracts.
2. **Focus retention on the first year.** 47.4% of customers in their first 12 months churn, falling to 9.5% after four years.
3. **Review the fiber optic offer.** Fiber customers churn at 41.9% vs 19.0% for DSL; worth checking whether price or service quality is the cause.
4. **Encourage automatic payments.** Electronic check users churn at 45.3%, compared with about 15–17% for automatic bank transfer and credit card.

## Power BI Dashboard
![Power BI customer churn dashboard](reports/powerbi-dashboard.png)

## Business Problem
Customer churn is important because losing customers reduces revenue. The goal is to identify customers who are at risk of leaving so the business can take retention actions.

## Dataset
[IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (7,043 customers, 21 columns). The dataset contains customer information such as tenure, contract type, internet service, monthly charges, total charges, payment method, and churn status.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook
- SQLite (SQL analysis)
- Power BI (dashboard)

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
- Customers with shorter tenure were more likely to churn (47.4% churn in the first year).
- Month-to-month contracts showed the highest churn (42.7%).
- Fiber optic internet customers had higher churn (41.9%).
- Electronic check was the payment method with the highest churn (45.3%).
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

The model's coefficients show what raises (red) and lowers (blue) churn risk:

![Top churn drivers](images/churn-drivers.png)

`TotalCharges` and `MonthlyCharges` overlap with `tenure` (total ≈ tenure × monthly), so their individual signs should not be read on their own.

## Project Structure
```
├── data/Telco-Customer-Churn.csv          # raw dataset
├── notebooks/customer-churn-prediction.ipynb  # cleaning, EDA, models, SQL
├── images/                                # charts used in this README
├── reports/                               # Power BI project (open customer_churn_dashboard_1.pbip)
└── requirements.txt
```

## How To Run
1. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

2. Open the notebook and run all cells:

   ```bash
   jupyter notebook notebooks/customer-churn-prediction.ipynb
   ```

   The SQL section creates `notebooks/customer_churn.db` locally (it is not committed).

3. Open `reports/customer_churn_dashboard_1.pbip` in Power BI Desktop. The data loads directly from this repository's CSV on GitHub, so no file path needs changing (an internet connection is required on first open).
