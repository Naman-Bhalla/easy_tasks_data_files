Healthcare Quality Metrics Task Assets
=====================================

Use `MetricData.csv` as the data source when building `HealthcareQualityMetrics.ods`.
The CSV already follows the required structure so you can focus on formulas, pivot
reporting, and chart creation while recording the workflow.

Key details from the prompt that guided the dataset:
- Rows 2-31 cycle through Patient Satisfaction, Readmission Rate, and Wait Time.
- Baselines are fixed at 100, 0.2, and 30 for the respective metrics.
- Targets apply a 0.55-0.95 improvement factor; actuals stay between each baseline
  and target to support the growth and status formulas you will add in column E-G.
- Column headers expected on Sheet1: Metric, Baseline, Target, Actual, Growth,
  Status, Quality Score.

Suggested workflow while recording:
1. Create a blank Calc workbook named `HealthcareQualityMetrics.ods`.
2. Import or paste the CSV contents into Sheet1 renamed to `MetricData`, starting at A1.
3. Add the formulas outlined in the prompt for columns E-G and extend them through row 31.
4. Format Actual (column D) with two decimals, Growth (column E) as percentage, and
   Quality Score (column G) as a numeric value. Apply conditional bolding on column F
   when the status reads "Met".
5. Insert Sheet2 named `QualityReport`, build the pivot table using Metrics as rows with:
   Average of Growth, Median of Quality Score, and Count of Metric.
6. Create the requested area chart (title "Quality Improvements") that compares
   Metric vs Growth % vs Quality Score across the range E1:I10 as described.

These assets ensure every numeric input is ready beforehand while still leaving all
spreadsheet construction steps for the screen recording.
