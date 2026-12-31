# House Price Prediction using Machine Learning

## Project Overview
This project focuses on predicting house prices using Machine Learning techniques. The Housing dataset contains 545 records and 13 features, including area, bedrooms, bathrooms, stories, parking, and furnishing status.

## Dataset
- **Dataset:** Housing.csv
- **Records:** 545
- **Features:** 12 independent variables
- **Target Variable:** Price
- **Task:** Regression

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Joblib
- Jupyter Notebook

## Project Workflow
1. Data loading and exploration
2. Missing value and duplicate checking
3. Statistical analysis and data visualization
4. Categorical feature encoding using One-Hot Encoding
5. Train-test splitting
6. Simple Linear Regression using area
7. Multiple Linear Regression using all features
8. Model evaluation using R², MAE, and RMSE
9. Multicollinearity analysis using VIF
10. Model saving using Joblib

## Model Performance

| Metric | Simple Linear Regression | Multiple Linear Regression |
|---|---:|---:|
| R² Score | 0.2729 | 0.6529 |
| MAE | 1,474,748 | 970,043 |
| RMSE | 1,917,104 | 1,324,507 |

Multiple Linear Regression performed better than Simple Linear Regression because it considers multiple factors affecting house prices.

## Conclusion
The project demonstrates how regression techniques can be used to predict house prices. Multiple Linear Regression achieved an R² score of approximately 0.653, showing better predictive performance than using area alone.

The trained model was saved as `house_price_model.pkl` using Joblib for future predictions.