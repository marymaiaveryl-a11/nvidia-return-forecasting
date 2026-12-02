# Forecasting NVIDIA Stock Returns: ARIMA, ARIMAX and VAR

A group project (6 members) for the *Time Series Analysis in Finance* course at the University of Economics and Law, VNU-HCM, November 2026.
**My role:** team lead. I proposed the topic, designed the research framework, reviewed the R code, and wrote and edited the report.

## Question
Can NVIDIA's monthly log returns be explained and forecast from their own past, the S&P 500, and US macro variables?

## Data (03/2020 – 10/2026, monthly; daily for cointegration)
- **Prices:** NVDA and S&P 500 adjusted closes from Yahoo Finance via `quantmod`.
- **Macro series from FRED:**
  - 10-year Treasury yield (DGS10)
  - Fed funds rate (FEDFUNDS)
  - CPI (CPIAUCSL)
  - USD/EUR exchange rate (DEXUSEU)
- 80 monthly observations after cleaning, split into train and test by time.

## Methods
- **Stationarity and diagnostics:** ADF, Ljung–Box, Jarque–Bera, ARCH-LM.
- **Cointegration:** Phillips–Ouliaris test on daily NVDA vs S&P 500 prices.
- **Models:**
  - ARIMA, selected automatically;
  - ARIMAX with market and macro regressors;
  - VAR(2) with Granger causality, impulse responses (IRF) and variance decomposition (FEVD).
- **Out-of-sample evaluation:** RMSE, MAE, and R²_OOS against a zero-return benchmark.

## Key results
- NVDA and S&P 500 returns are strongly correlated in the same month (ρ ≈ 0.63 on the training set). However, **contemporaneous correlation is not predictability**.
- Automatic selection settles on **ARIMA(0,0,0)**: past returns alone carry no stable linear signal.
- The daily price pair is **not cointegrated**.
- VAR(2) over 16 out-of-sample months: RMSE 0.085, MAE 0.068, **R²_OOS = 1.68%**. The R² is positive but tiny, so we conclude the model is **not useful for trading**.

## What I took away
- Correlation, lagged predictability and long-run equilibrium are three different questions, and each needs its own test.
- Out-of-sample R² should be measured against a zero forecast, as in Campbell & Thompson (2008), not against the sample mean.
- Return forecasts are weak, but the volatility clustering detected by ARCH-LM is a usable signal. I followed this up in [fin-quant-research](https://github.com/marymaiaveryl-a11/fin-quant-research), where GARCH-based position sizing improved out-of-sample Sharpe.

## Reproduce
Open `nvidia_return_forecasting.Rmd` in RStudio and knit it. It downloads all data online.
Packages: `quantmod, forecast, tseries, xts, zoo, readr, FinTS, vars, rugarch, ggplot2`.
