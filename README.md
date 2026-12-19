# Quarter-Adjusted Damped Holt Revenue Forecast (R / Quarto)

A reproducible, calendar-adjusted revenue forecasting engine built in R and Quarto. Developed for B2B distribution revenue planning, this model uses a damped-trend Holt method with a 3-step intra-quarter seasonality adjustment, validated strictly via expanding-window walk-forward backtesting (no future data leakage).

## Key Features
- **Calendar-Adjusted Daily Pace:** Removes weekends and non-shipping holidays so 20-day and 23-day months compare on an apples-to-apples basis.
- **Damped Growth Trend:** Captures momentum while tapering the slope further out to prevent unrealistic 12-month spikes.
- **Intra-Quarter Rhythm:** Re-estimates a 3-bucket quarterly factor (quarter-start, mid-quarter, quarter-end) strictly inside each training window.
- **Blind Walk-Forward Validation:** Benchmarks Quarter-Adj Holt against EWMA, 3-month moving average, unadjusted damped Holt, and split-stream Holt models.
- **Mid-Month Pacing & Rolling 12M Outlook:** Combines Day-1 forecasts with live MTD billings, remaining shipping days, open orders, and an optional audit-log CSV.
- **Fully Reproducible:** Includes a built-in synthetic data generator (`use_synthetic <- TRUE`) so anyone can render the report immediately without proprietary data.

## Validation Note (v2)
This version replaces an earlier prototype that used leave-one-out testing (which introduced future data leakage). Switching to strict expanding-window walk-forward validation on closed real-world data cut out-of-sample error from ~13.9% (legacy spreadsheet benchmark) and 10.6% (EWMA baseline) down to **8.3% MAPE** full-year and **4.4% MAPE** over the trailing 5 closed months.

## How to Run
1. Open `quarter_adj_holt_forecast.qmd` in RStudio or Positron.
2. Ensure these packages are installed: `dplyr`, `readr`, `lubridate`, `purrr`, `ggplot2`, `scales`, `knitr`.
3. Click **Render** to build the HTML report using the built-in synthetic dataset.
