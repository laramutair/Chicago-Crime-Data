# Chicago Crime Data — Time Series Forecasting

Forecasting monthly crime counts in Chicago using SARIMA models to support 6-month resource allocation planning for law enforcement.

## Project Overview

This project analyzes 20+ years of Chicago crime data (2001–2022) in two parts:

**Part 1 — Exploratory Data Analysis**
- Comparing crime volume across police districts
- Analyzing crime trends over the years
- Identifying monthly/seasonal crime patterns

**Part 2 — Time Series Forecasting**
Two crime types — **Theft** and **Battery** — were selected for a full forecasting workflow:
1. Aggregate crime records into monthly time series counts
2. Check and handle missing values
3. Decompose the series to detect seasonality
4. Test for stationarity (ADF test) and determine differencing order (`d`, `D`)
5. Use ACF/PACF plots to estimate initial SARIMA orders
6. Split data into train/test (last 6 months held out)
7. Fit a manually-specified SARIMA model and evaluate on the test set
8. Fit an auto-tuned model using `pmdarima.auto_arima` and evaluate on the test set
9. Compare both models and select a final model per crime type, with justification
10. Refit the selected model on the full dataset and forecast 6 months into the future
11. Compare both crimes on forecasted volume, net change, and percent change
12. Deliver resource-allocation recommendations for stakeholders

## Data

Source: [Chicago Crime Data](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2/about_data), City of Chicago crime records, 2001–2022.

## Key Results

| Crime | Final Model | Test MAE | Test RMSE | Test R² | Test MAPE |
|---|---|---|---|---|---|
| Theft | auto_arima SARIMA(1,1,0)(1,0,[1,2],12) | 211.16 | 269.82 | 0.587 | 4.27% |
| Battery | Manual SARIMA(1,1,1)(1,0,0,12) | 79.33 | 103.50 | 0.889 | 2.40% |

**6-month forward forecast:**

| Crime | Net Change | Percent Change |
|---|---|---|
| Theft | +889.4 | +22.06% |
| Battery | +980.1 | +35.04% |

**Findings:**
- Theft has the highest absolute forecasted monthly count at the end of the forecast horizon.
- Battery has the highest net change and highest percent change, indicating a faster-growing trend.

**Recommendation:** Maintain the largest share of police resources on Theft given its higher volume, while increasing allocation toward Battery-prevention programs given its accelerating growth rate.

## Tech Stack

- Python, pandas, numpy
- statsmodels (`tsa.seasonal_decompose`, `tsa.ARIMA`/`SARIMAX`, ADF test, ACF/PACF)
- pmdarima (`auto_arima`, `ndiffs`/`nsdiffs`)
- matplotlib, seaborn
- scikit-learn (regression metrics)

## Tableau Dashboard

🔗 [View Interactive Dashboard on Tableau Public](https://public.tableau.com/views/DashboardsCore/MainDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## Repository Structure

```
├── Project_3.ipynb        # Full analysis notebook (EDA + forecasting)
└── README.md
```
