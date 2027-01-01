# House Price Prediction with Linear Regression

Oasis Infobyte SIP, Data Analytics, Level 2, Task 1

## Objective
Predict house sale prices from features describing quality, size, age and location.

## Dataset
Kaggle: [House Prices - Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) (`train.csv`, 1460 rows, 81 columns).

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook

## Steps
1. Explored the data, missing values and the distribution of `SalePrice`.
2. Reviewed correlations and selected features.
3. Created `HouseAge`, handled missing values and one-hot encoded categories.
4. Split the data 80/20 and filled `LotFrontage` with the training median.
5. Trained and evaluated Linear Regression.
6. Analysed residuals and coefficients.
7. Compared Linear, Ridge and Lasso models.

## Results

| Model  | RMSE ($) | R²    |
|--------|----------|-------|
| Linear | 34,752   | 0.843 |
| Ridge  | 35,038   | 0.840 |
| Lasso  | 34,739   | 0.843 |

## Key Findings
- Linear Regression explains about 84% of price variation on the test data.
- NoRidge and StoneBr have the largest positive neighborhood coefficients, relative to Blmngtn.
- Lower basement quality categories reduce the predicted price relative to excellent quality.
- The most expensive houses are largely under-predicted.

## Limitations and Next Steps
- Results come from a single train/test split; cross-validation would be more reliable.
- A log transformation of `SalePrice` could reduce the widening errors.
