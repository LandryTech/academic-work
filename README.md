# Academic Work

Selected projects, reports, and papers from my B.S. in Applied Artificial Intelligence (Data Science minor) at **Wentworth Institute of Technology**.

Each project has its own README with the question, method, key results, and how to run it. Every report includes the full R Markdown source and data so the results can be reproduced.

**Kaden Landry** · [Portfolio](https://landrytech.github.io) · [LinkedIn](https://www.linkedin.com/in/kadenlandry) · [GitHub](https://github.com/LandryTech)

---

## Data Analysis & Machine Learning

| Project | Summary | Methods | Tools |
|---|---|---|---|
| [**Gym Occupancy Modeling**](data-analysis/ts-gym-occupancy/) ⭐ | Forecasting gym crowds from data I collected myself. Found the post-spring-break drop was a slow fade, not a sudden one, and that weather has no effect. | SARIMA, intervention analysis, Granger causality | R |
| [**Predicting Household Expenditure**](data-analysis/ml-household-expenditure/) | Compared 5 models on regression (healthcare spending) and classification (car ownership). Random Forest cut error by 74%. | Random Forest, SVM, PCA, Logistic Regression, KNN, Decision Trees | R |
| [**Bluebikes Ridership Forecasting**](data-analysis/ts-bluebikes-forecasting/) | 11 years of Boston bike share trips. Measured growth and seasonality and forecast the last two years. | Seasonal means + trend, stationarity transforms | R |
| [**Electricity Production: ARIMA vs. SARIMA**](data-analysis/ts-electricity-sarima/) | 33 years of US electricity data. SARIMA forecasts were about 4x more accurate than ARIMA. | ARIMA, SARIMA, ADF, Ljung-Box | R |

## Writing

| Paper | Summary |
|---|---|
| [**Beyond the Frame: The Hidden Costs of the Generative AI Revolution**](writing/ai-ethics-deepfakes/) | AI ethics research paper on deepfakes: gender-based harm, threats to democratic trust, and the environmental cost of AI infrastructure. |

## Related Project Repos

Course projects that grew into full codebases live in their own repos, with their write-ups and presentations in each `docs/` folder:

- [**Raygen**](https://github.com/LandryTech/Raygen): Java raycasting engine (COMP1050, team of 3)
- [**Collab-Canvas**](https://github.com/LandryTech/Collab-Canvas): Real-time collaborative whiteboard (team of 2)
- [**OccupancyInsight**](https://github.com/LandryTech/OccupancyInsight): Gym occupancy data pipeline and ML models

---

## Repository Structure

```
academic-work/
├── data-analysis/
│   ├── ml-household-expenditure/
│   ├── ts-bluebikes-forecasting/
│   ├── ts-electricity-sarima/
│   └── ts-gym-occupancy/        → links to OccupancyInsight
└── writing/
    └── ai-ethics-deepfakes/
```

## A Note on AI Use

Some of these projects used Claude (Anthropic) as a support tool for things like syntax help, plot formatting, and data cleaning scripts. Where it was used, the report says exactly how. All analysis and interpretation is my own.
