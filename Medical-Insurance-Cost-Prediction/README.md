# Medical Insurance Cost Prediction

A machine learning model that predicts how much a person pays for medical insurance.

**Tools:** Python (Pandas, Scikit-learn, Matplotlib), Jupyter Notebook
**Data:** [Medical insurance data](https://github.com/stedy/Machine-Learning-with-R-datasets/blob/master/insurance.csv) (1,338 people in the USA)

## Files

| File | What it is |
|---|---|
| `insurance.csv` | The dataset |
| `analysis.ipynb` | All the code |

## Results

| Model | R² score | Average error |
|---|---|---|
| Linear Regression | 0.81 | $4,177 |
| **Random Forest** | **0.90** | **$2,431** |

The random forest is the better model.

![Cost by smoker](Images/cost_by_smoker.png)
![What drives insurance cost](Images/feature_importance.png)

## Key findings

- Smokers pay almost 4 times more than non-smokers.
- Smoking, BMI and age are the main reasons for a high cost.

## How to run

```
pip install pandas scikit-learn matplotlib jupyter
jupyter notebook analysis.ipynb
```
