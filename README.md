# Financial Time Series Forecasting and Volatility Modeling

This project was completed as part of the DS207 Time Series Forecasting course at the American University of Armenia. The project analyzes and compares the stock price behavior, forecasting performance, and short-term volatility/risk of two major European banks: BNP Paribas and Deutsche Bank.

## Project Overview

The main goal of the project was to compare traditional time series models, machine learning models, and deep learning models for one-step-ahead stock price forecasting. In addition to price forecasting, the project also used GARCH volatility modeling to compare the short-term risk behavior of BNP Paribas and Deutsche Bank.

The analysis showed that stock prices are noisy, volatile, and non-stationary, making accurate short-term forecasting difficult. Complex ML and DL models performed similarly to simple baselines, while volatility modeling provided more meaningful insight into risk differences between the two banks.

## Assets Analyzed

- BNP Paribas — ticker: `BNP.PA`
- Deutsche Bank — ticker: `DBK.DE`

## Data Source

The data was downloaded from Yahoo Finance using the `yfinance` Python library.

- Time period: January 1, 2000 to April 30, 2026
- Frequency: Daily trading-day observations
- Main modeling variable: Adjusted closing price
- BNP Paribas observations: 6,764
- Deutsche Bank observations: 6,727

The raw dataset is not included in this repository because it can be downloaded using `yfinance`.

## Tools and Libraries Used

- Python
- yfinance
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- LSTM / GRU
- GARCH volatility modeling
- Jupyter Notebook

## Methods Used

### Exploratory Time Series Analysis

- Historical adjusted close price visualization
- Return analysis
- ACF and PACF plots for returns
- ACF and PACF plots for squared returns
- Stationarity testing using the Augmented Dickey-Fuller test

### Forecasting Models

- Naive forecasting
- Holt’s double exponential smoothing
- Holt’s damped trend method
- Linear Regression
- Support Vector Regression
- Random Forest
- XGBoost
- LSTM
- GRU

### Volatility Modeling

- Log return transformation
- GARCH model comparison
- Residual diagnostics using QQ plots and Ljung-Box tests
- Final GARCH volatility modeling for bank-level risk comparison

## Evaluation Setup

- Chronological train-test split
- Last 150 trading days used as the test period
- Final comparison based on 140 common forecast days
- One-step-ahead forecasting setup
- Price reconstruction from predicted price differences

## Evaluation Metrics

- MAE
- RMSE
- MAPE

GARCH models were evaluated separately because they model volatility/risk rather than direct stock price levels.

## Key Findings

- Both bank stock price series were non-stationary in their original price levels.
- After transformation, first differences and log returns became suitable for modeling.
- Return ACF/PACF plots showed weak autocorrelation, suggesting that daily returns behave close to white noise.
- Squared returns showed stronger autocorrelation, supporting the use of GARCH for volatility modeling.
- Complex ML and DL models showed little or no meaningful improvement over the Naive baseline.
- Deutsche Bank showed higher realized short-term volatility than BNP Paribas.
- Volatility modeling was more useful for risk comparison than historical prices alone were for accurate price forecasting.

## Repository Structure

```text
financial-time-series-forecasting-volatility/
├── README.md
├── report/
│   └── Aleks_Mantashyan_DS207_Final_Project_Report.pdf
├── code/
│   └── DS207_Final_Project_Aleks_Mantashyan.ipynb
```

## Files

- `report/` contains the final project report.
- `code/` contains the Jupyter Notebook used for analysis and modeling.

## Data Note

The raw financial data is not included in this repository. It can be downloaded from Yahoo Finance using the `yfinance` library and the tickers `BNP.PA` and `DBK.DE`.

## Skills Demonstrated

- Financial time series analysis
- Forecasting model comparison
- Machine learning for time series
- Deep learning sequence models
- Volatility and risk modeling
- Statistical diagnostics
- Data visualization
- Model evaluation and interpretation

## Author

Aleks Mantashyan  
Data Science Student  
American University of Armenia
