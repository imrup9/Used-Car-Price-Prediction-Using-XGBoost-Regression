# Used Car Price Prediction Using XGBoost Regression

This project builds an end-to-end machine learning pipeline to predict the selling price of used cars based on historical data.

## Project Overview
The used car market suffers from pricing inconsistencies. By leveraging the XGBoost Regressor, this project establishes a data-driven benchmark to estimate vehicle values accurately.

## Workflow
1.  **Exploratory Data Analysis**: Visualized pricing distributions, brand popularity, and feature correlations.
2.  **Data Preprocessing**: Handled categorical encoding and cleaning.
3.  **Modeling**: Developed an XGBoost regressor with GridSearchCV for hyperparameter optimization.
4.  **Evaluation**: Validated the model using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² score.

## Key Findings
-   **Performance**: The optimized XGBoost model provides high predictive accuracy.
-   **Feature Importance**: Vehicle age, engine capacity, and max power are the strongest indicators of price.

## Requirements
-   Python 3.x
-   Pandas, NumPy, Matplotlib, Seaborn
-   Scikit-Learn, XGBoost, Joblib

## How to use
Run the `Used_Car_Price_Prediction.ipynb` file in a Jupyter environment. The final model is saved as `xgb_used_car_price.pkl`.

Generated with Claude Code
