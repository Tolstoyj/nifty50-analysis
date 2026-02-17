# NIFTY 50 Index & Constituent Stocks Analysis

Exploratory data analysis, time-series forecasting, and risk analytics for the NIFTY 50 index and its constituent stocks.

## Notebooks

| Notebook | Description |
|----------|-------------|
| **01_nifty50_eda** | EDA: structure, missingness, trend, returns, volatility, correlation, alignment |
| **02_nifty50_forecasting** | Forecasting: ARIMA, SARIMA, Prophet, XGBoost, LightGBM with walk-forward validation |
| **risk_analysis** | Risk: VaR/CVaR, backtesting, rolling beta, drawdown, stress-period correlation |

## Data Source

**Dataset:** [NIFTY 50 Index & Its 50 Constituent Stocks Data](https://www.kaggle.com/datasets/kaushalnandania/nifty-50-and-company-data)

**Dataset owner:** [Kaushal Nandaniya](https://www.kaggle.com/kaushalnandania) — Data of Nifty 50 index and all 50 companies till now.

## Usage

Notebooks support both local and Kaggle:
- **Local:** Place data in `dataset/` (see `dataset/nifty_data.csv`, `dataset/nifty50_stocks/*.csv`)
- **Kaggle:** Add dataset as input; path `/kaggle/input/nifty-50-and-company-data`

## Requirements

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy statsmodels xgboost lightgbm prophet
```
