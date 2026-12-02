# ARIMA vs. SARIMA for Monthly US Electricity Production

**Course:** Time Series Analysis, Project 2 · Wentworth Institute of Technology · Fall 2026
**Tools:** R (TSA, tseries, forecast)

Does adding seasonal terms actually improve a forecast? I compared two ARIMA models against three SARIMA models on 33 years of US electricity production, choosing every model order from the ACF and PACF.

**Report:** [report.pdf](report.pdf) · **Source:** [report.Rmd](report.Rmd)

---

## Results

Trained through January 2016 and forecast the last 24 months.

| Model | AIC | Train MSE | Test MSE |
|---|---|---|---|
| ARIMA(1,1,1) | -928.5 | 39.48 | 588.53 |
| ARIMA(2,1,2) | -1290.6 | 13.94 | 68.45 |
| SARIMA(2,1,0)(0,1,1)[12] | -1620.1 | 5.23 | 24.94 |
| SARIMA(0,1,2)(0,1,1)[12] | -1648.6 | 4.89 | 18.14 |
| **SARIMA(1,1,1)(0,1,1)[12]** | **-1655.5** | **4.78** | **16.94** |

---

## Findings

- **Seasonal terms win by a lot.** The best SARIMA is off by about 4.1 index points a month, versus about 8.3 for the best ARIMA. It's about 4 times better on test MSE.
- **ARIMA can't hold the seasons.** ARIMA(2,1,2) tries to copy the cycle with AR terms (0.98, -0.88), but its forecast drifts out of phase and predicts peaks where the data dips by late 2017.
- **Two peaks a year.** Winter is highest (heating), summer is second (AC), and spring and fall are the lows.
- **Trend levels off.** Production climbed from 1985 to about 2008, then flattened around 100 to 104.
- **Good coverage.** 21 of the 24 test months fall inside the SARIMA 95% interval. The misses are winter months where the weather was unusual.

---

## Method

1. Checked stationarity with the ADF test. It passed around a trend, but the seasonal pattern was still there.
2. Took a log, a regular difference, and a lag 12 seasonal difference.
3. Picked candidate orders from the ACF and PACF for both the ARIMA and SARIMA models.
4. Compared models with AIC, BIC, and train and test MSE (back-transformed from the log scale).
5. Checked residuals with residual plots, the ACF, and a Ljung-Box test at lag 24.

**Limitations:** there's no temperature input, so the model misses unusual winters. The test window is 24 months.

---

## Data

`data/Electric_Production.csv` is the Federal Reserve industrial production index for electric and gas utilities (FRED series `IPG2211A2N`), monthly from January 1985 to January 2018, for 397 months.

## Running It

```r
install.packages(c("TSA", "tseries", "forecast"))
rmarkdown::render("report.Rmd")
```
