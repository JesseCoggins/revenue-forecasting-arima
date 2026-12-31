# Revenue data source

This project uses `hospital_revenue_raw.csv`, a daily hospital-revenue dataset provided through WGU coursework. It contains 731 consecutive days. The other CSVs are prepared splits and forecast-evaluation outputs derived in the notebook. Forecast errors are expressed in the source revenue units.

The source file matches `medical_clean.csv` for D603 Task 3. Days are numbered 1–731. The course dictionary gives daily revenue in millions of dollars. Fifty values are negative, including the minimum of −4.423 million on day 28. Their accounting meaning is unclear. The model uses them as supplied.

Training and test files retain the pandas row index. Add one to that index to obtain the day number. The paired evaluation has an explicit Day column. Reruns write to the project’s `outputs/` directory. The file `forecast_schedules.csv` in that folder adds the daily forecast with fixed coefficients to the paired evaluation. In `window_squared_errors.csv`, each cutoff is the final observed day. The last three columns contain squared errors in millions of dollars squared. Average over cutoffs before taking the square root.
