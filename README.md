# Stock Market Analysis with Python

## Overview

This project explores historical stock market data using Python, machine learning, and statistical analysis. The objective is to analyze stock price movements, evaluate trading strategies, and investigate the relationship between portfolio risk and expected returns.

Historical stock data was retrieved from Yahoo Finance using the yfinance API.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels
- yfinance
- Jupyter Notebook

## Project Components

### 1. Data Collection and Preprocessing
- Retrieved historical stock prices from Yahoo Finance.
- Handled missing values and duplicate observations.
- Calculated daily returns and moving averages.

### 2. Exploratory Data Analysis
- Visualized historical stock price movements.
- Generated descriptive statistics.
- Examined correlations and volatility across multiple stocks.

### 3. Machine Learning

Developed and evaluated three classification models to predict the direction of Apple's next trading day using daily returns and 10-day and 50-day moving averages.

| Model | Accuracy |
|---|---:|
| Random Forest | 51.55% |
| Logistic Regression | 53.29% |
| Support Vector Machine | 53.91% |
| Always Predict Up (Baseline) | 53.35% |

Models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

### 4. Trading Strategy Backtesting

Implemented and backtested two trading strategies using historical stock data.

- **Moving Average Crossover:** Generated buy and sell signals using 10-day and 50-day moving averages.
- **Mean Reversion:** Used the Relative Strength Index (RSI) to identify potential entry and exit points.

### 5. Capital Asset Pricing Model (CAPM)

Applied Ordinary Least Squares (OLS) regression to estimate alpha and beta for individual stocks relative to the S&P 500.

| Stock | Beta |
|---|---:|
| Tesla (TSLA) | 2.21 |
| Microsoft (MSFT) | 0.98 |
| Goldman Sachs (GS) | 1.58 |

### 6. Portfolio Optimization

Constructed an efficient frontier to evaluate the relationship between expected returns and portfolio volatility across five stocks.

- NVIDIA (NVDA)
- Alphabet (GOOGL)
- Goldman Sachs (GS)
- Eli Lilly (LLY)
- Walmart (WMT)

Used constrained optimization to identify the portfolio allocation with the lowest estimated volatility.

## Key Findings

- The Support Vector Machine achieved the highest classification accuracy at 53.91%, marginally outperforming the baseline of 53.35%.
- Tesla exhibited the highest market sensitivity among the three stocks evaluated in the CAPM analysis.
- The minimum-volatility portfolio achieved an estimated annualized volatility of 17.23%.
- The NVIDIA mean reversion strategy generated a simulated return of 53.60% from May 2024 to May 2025, before transaction costs and taxes.

## Limitations and Future Improvements

- Implement chronological train-test splitting to better evaluate forecasting performance.
- Incorporate transaction costs into trading strategy backtesting.
- Explore additional technical indicators and machine learning models.
- Evaluate trading strategies across different market conditions.

## How to Run

1. Download the Jupyter Notebook.
2. Open it in Google Colab, Jupyter Notebook, or VS Code.
3. Install the required dependencies if necessary.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels yfinance
```

4. Run all cells in sequential order.

## Project Notebook

[View Stock Market Analysis](./stock_market_analysis_project.ipynb)

## Data Source

Historical stock market data was retrieved from [Yahoo Finance](https://finance.yahoo.com/) using the `yfinance` Python library.
