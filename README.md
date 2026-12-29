# Solana Price Prediction Using Machine Learning

## Project Overview

This project explores historical Solana (SOL) cryptocurrency price data using Python and machine learning techniques.

The main objective is to analyze historical market data, perform exploratory data analysis (EDA), create new features, and build regression models to predict Solana's closing price.

## Dataset

The dataset contains 1,368 records with the following columns:

- `time`: Trading date
- `Open`: Opening price
- `High`: Highest price
- `Low`: Lowest price
- `Close`: Closing price
- `Volume`: Trading volume

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Data Processing & Feature Engineering

The following steps were performed:

1. Data loading and exploration.
2. Statistical analysis using Pandas.
3. Missing value detection and handling.
4. Correlation analysis.
5. Feature engineering.

### Created Features

- `Daily_Change`: Daily closing price difference.
- `price_range`: Difference between daily high and low prices.
- `Average_Price`: Average of daily high and low prices.

## Machine Learning Models

Two regression algorithms were implemented:

1. Linear Regression
2. Poisson Regression

## Model Evaluation

The models were evaluated using:

- Mean Squared Error (MSE)
- R² Score

**Note:** The initial Linear Regression results may be affected by data leakage because some features contain information from the same day as the target variable. The reported performance should not be considered a reliable measure of real-world forecasting accuracy.

## Future Improvements

- Implement time-based train-test splitting.
- Prevent target leakage through proper feature engineering.
- Add lagged price and volume features.
- Experiment with Random Forest and other regression models.
- Improve model evaluation using time-series validation.

## Project Status

Educational project — continuously improving machine learning and data analysis skills.

## Author

Created as part of my journey in Python, Data Analysis, and Machine Learning.
