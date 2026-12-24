# Multi-Asset-comparison-tool
Evaluate any asset for any time range that is feasbile on Tiingo, compare Beta (market risk), Rho (correlation), Rho-squared (co-movement), comparative volatility and Jensen's Alpha. 

# ETF Market Risk: Beta and Jensen's Alpha

A Python notebook that measures how an ETF or stock moves with a market
benchmark such as SPY, QQQ or IWM. Choose two tickers and a date range, and it
downloads adjusted daily closing prices from Tiingo and calculates log returns.

## What it does
- Pearson correlation and co-movement (ρ²)
- Relative volatility
- Beta, calculated as ρ × (σ_ETF / σ_Index)
- Annualised Jensen's alpha for a chosen risk-free rate
- Joint plot of ETF and benchmark returns with a fitted regression line

## Why
Beta is often described as relative volatility, but that is only true when
ρ = 1. This project reports correlation and relative volatility separately, to
show how each one contributes to Beta.

## Running it
1. Install: `pip install jupyterlab numpy pandas matplotlib seaborn tiingo`
2. Get a Tiingo API key and set it as the `TIINGO_API_KEY` environment variable
3. Run the notebook and enter the tickers and dates, e.g. `QQQ SPY`

## Limitations
- Alpha uses log returns, which approximates the usual simple-return definition
- Estimates depend on the sample period, and alpha is noisy over short ones
- No standard errors or confidence intervals yet

## Planned
- Return distributions, QQ-plots and normality tests
- Sharpe and Sortino ratios
- GARCH-VaR risk forecasts
- Stochastic model calibration

For educational use only, not financial advice.
