SOLAR PLANT DAILY LOG ANALYSIS

01_cleaned_plant_daily_log.csv: deduplicated data, normalized IDs, numeric parsing and quality/anomaly flags.
02_flagged_anomaly_days.csv: readings outside each plant's July mean ± 3 population SD range.
03_plant_analysis.xlsx: cleaned log, July baselines, flagged days and consecutive anomaly streaks.
04_service_team_report.docx and 05_service_team_report.pdf: charts and 7-sentence service recommendation.
charts/: line charts for MG-07, MG-11 and MG-12.

Cleaning: removed exact duplicate rows; converted decimal commas; flagged missing/non-numeric, negative and implausibly high readings.
Caution: ±3 SD is a screening range only; it is not weather-normalized PI.
