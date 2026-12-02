# Forecasting Monthly Bluebikes Ridership in Boston

**Course:** Time Series Analysis, Project 1 · Wentworth Institute of Technology · Fall 2026
**Tools:** R (TSA, tseries, forecast)

How seasonal is Boston's bike share, and is it still growing? I pulled every Bluebikes trip from January 2015 to September 2026, rolled them up into 141 monthly totals, and fit a seasonal means model with a linear trend.

**Report:** [report.pdf](report.pdf) · **Source:** [report.Rmd](report.Rmd)

---

## Findings

- **Still growing.** Busy months went from about 175,000 trips in 2015 to about 590,000 now. The model puts growth at about **31,600 more trips per month each year**.
- **Peaks late summer.** July through September run about 272,000 trips above January, probably helped by students coming back in the fall. December through February are flat and about equal.
- **Good fit, with one clear flaw.** R² is about 0.89, but the test RMSE is about **71,000 trips a month**. The model uses the same seasonal swing every year, so it guesses too high in winter and too low in summer as the gap between seasons grows.
- **COVID shows up clearly.** Spring 2020 is the biggest outlier, with a rebound in 2021.

---

## Method

1. Downloaded the monthly trip files and combined them into daily counts (`data/bluebikes_daily.csv`), then summed them into months.
2. Took a log and a lag 12 seasonal difference to make the series stationary. The ACF of the result points to AR(1).
3. Fit a seasonal means model with a linear time trend.
4. Trained on data through September 2024 and tested on the last 24 months.

**Next step:** fit an AR(1) or SARIMA model to the stationary series to handle the growing seasonal swings.

---

## Data

Trip data comes from [Bluebikes System Data](https://bluebikes.com/system-data). `data/bluebikes_daily.csv` has one row per day (`date`, `trips`).

## Running It

```r
install.packages(c("TSA", "tseries", "forecast"))
rmarkdown::render("report.Rmd")
```
