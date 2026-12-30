# Credit Card Fraud Detection

A machine learning model that finds fraud in credit card payments, where fraud is very rare (only 0.17% of payments).

**Tools:** Python (Pandas, Scikit-learn, Matplotlib), Jupyter Notebook
**Data:** [Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), 284,807 payments and 492 fraud cases ([copy used here](https://github.com/imsanjoykb/Credit-Card-Fraud-Detection/tree/master/Data))

## Steps

1. Load the data and compare fraud and normal payments.
2. Scale the columns and split the data: 80% to train, 20% to test (with the same fraud share in both).
3. Show why **accuracy** is not a good score when fraud is so rare.
4. Train 2 models: logistic regression (balanced for rare fraud) and random forest.
5. Compare them using **precision** (of the payments flagged, how many were fraud) and **recall** (of all fraud, how much was found).

All the code is in [`analysis.ipynb`](analysis.ipynb).

## Results (test data: 56,962 payments, 98 fraud)

| Model | Fraud found | Fraud missed | False alarms | Precision | Recall |
|---|---|---|---|---|---|
| Logistic Regression (balanced) | 90 | 8 | 1,386 | 0.061 | 0.918 |
| **Random Forest** | **80** | 18 | **5** | **0.941** | 0.816 |

![Confusion matrices](images/confusion_matrices.png)

## Key findings

- Saying "normal" for every payment is **99.83%** accurate but finds no fraud. This is why accuracy is not used here.
- **Random forest** is the best model: it finds 80 of 98 fraud cases with only 5 false alarms.
- Logistic regression finds a few more fraud cases, but it would wrongly block 1,386 honest payments.

## How to run

```
pip install pandas scikit-learn matplotlib jupyter
jupyter notebook analysis.ipynb
```
