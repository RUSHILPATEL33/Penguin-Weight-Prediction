# Penguin Weight Prediction 🐧

An end-to-end Machine Learning regression project that predicts penguin body weight using physical characteristics.

## Project Overview

This project uses the Palmer Penguins dataset to predict `body_mass_g` using features such as species, island, bill measurements, flipper length, and sex.

## Tech Stack

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn

## Machine Learning Workflow

1. Data loading and exploration
2. Missing value analysis
3. Feature and target separation
4. Train-test split
5. Numerical preprocessing using median imputation and StandardScaler
6. Categorical preprocessing using most frequent imputation and OneHotEncoder
7. ColumnTransformer
8. Scikit-learn Pipeline
9. Random Forest Regression
10. Model evaluation
11. Prediction on new raw data

## Model Performance

| Metric | Result |
|---|---:|
| MAE | 263.21 |
| MSE | 108424.28 |
| RMSE | 329.28 |
| R² Score | 0.837 |

## Key Learning

- Handling missing numerical and categorical values
- Understanding feature scaling and encoding
- Building preprocessing workflows using ColumnTransformer
- Combining preprocessing and model training using Pipeline
- Making predictions directly from raw input data

## Dataset

Palmer Penguins dataset, loaded using Seaborn.

## Future Improvements

- Hyperparameter tuning
- Model comparison
- Model deployment

---

**Status:** Learning project completed through Pipeline implementation and evaluation.
