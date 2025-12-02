Experiment Series: Adaptive Catalyst Efficiency Trials
Purpose: Measure how process variables influence emission-neutralizing catalysts under repeated stress tests.

Columns in experiment_results.csv:
- Experiment ID: Unique test reference already randomized for you.
- Variable: Primary factor under examination (Temperature Gradient, Pressure Variation, Catalyst Ratio, pH Adjustment, UV Exposure).
- Test1/Test2/Test3: Three sequential trial measurements for the same variable setting using identical catalyst batches.
- Control: Baseline output from reference equipment operated under standard settings on the same day.

How to use for the LibreOffice Calc task:
1. Import the CSV to Sheet2 so you have 22 populated records.
2. Maintain the numeric precision; later apply scientific notation formatting to every metric column.
3. For variance, compare the average of Test1-3 against the Control value (suggested formula: =(AVERAGE(C2:E2)-F2)/F2 ).
4. Conditional formatting hint: highlight the variance column red when the absolute percentage exceeds 10%.
5. Build a pivot on Sheet3 grouped by Variable to calculate the mean of each test metric and Control; add average variance as well.
6. Use the pivot output to drive the bubble chart in Sheet4 (e.g., mean test average vs. control with bubble size set to mean variance).

All sensor readings are already scaled to engineering units so they look realistic in scientific notation.
