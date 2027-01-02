# Additional checks

[Project overview](../README.md)

## Updating without refitting

Besides the single forecast and the daily refits, a third comparison updates the last observation each day but keeps the original coefficients. Its MAE was 0.3526 and RMSE was 0.4404 million. New observations explain most of the difference in this sample. Daily refitting added no clear advantage. The notebook also exports all four schedules to `outputs/forecast_schedules.csv` for comparison. [Fixed-origin and daily-refit forecasts for all 146 holdout days](../data/forecast_evaluation.csv)

## How the horizon changes the conclusion

For 117 overlapping 30-day windows, keeping the latest observed level flat gave lower pooled daily-level RMSE (2.7852 million) than the integrated ARIMA model with drift (2.8351 million). For 30-day sums the two errors were 67.29 and 68.87 million. This retrospective check reuses dates. A later untouched period would be needed to evaluate a new forecasting rule.
