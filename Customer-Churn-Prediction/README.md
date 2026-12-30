# Customer Churn Prediction

A machine learning model that predicts which telecom customers will leave the company (churn), and shows the main reasons.

**Tools:** Python (Pandas, Scikit-learn, Matplotlib), Jupyter Notebook
**Data:** [IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d/tree/master/data), 7,043 customers

## Steps

1. Clean the data (11 customers had no total charges).
2. Look at churn by contract type and by how long customers have stayed.
3. Turn text columns into numbers and split the data: 80% to train, 20% to test.
4. Train 2 models (logistic regression and random forest) and compare them.
5. Use the model weights to find what makes customers leave or stay.

All the code is in [`analysis.ipynb`](analysis.ipynb).

## Results

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| **Logistic Regression** | **0.804** | 0.648 | **0.572** | **0.608** |
| Random Forest | 0.797 | 0.661 | 0.484 | 0.559 |

**Recall** is the share of customers who left that the model found. Logistic regression finds more of them, so it is the better model here.

![Reasons to stay and leave](images/churn_drivers.png)

## Key findings

- **26.6%** of customers left. **42.7%** of month-to-month customers left, but only **2.8%** of customers on 2-year contracts.
- Almost half of customers in their **first year** left (47.7%).
- Customers with **fibre optic** internet, **streaming** services or who pay by **electronic check** are more likely to leave.
- **Idea for the company:** offer new and month-to-month customers a discount to move to a longer contract.

## How to run

```
pip install pandas scikit-learn matplotlib jupyter
jupyter notebook analysis.ipynb
```
