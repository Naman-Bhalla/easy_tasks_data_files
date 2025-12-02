Task: Create `BudgetAnalysis.ods` with sheet `Budget` containing 16 rows of Category/Budgeted/Actual data, apply the conditional formatting rules, bold headers, calculate the average of Actual in D1, and insert a B vs C line chart.

Use `BudgetData.csv` for the row values:
- Columns already in the required order (Category, Budgeted, Actual).
- 16 categories with realistic monthly amounts.
- Includes cases where Actual > Budgeted and Actual < 85% of Budgeted so you can see both green and red highlights after applying the rules.

Suggested workflow:
1. Open the CSV in Calc (or copy/paste into a blank sheet) and save the workbook as `BudgetAnalysis.ods`.
2. Rename the sheet to `Budget` if needed.
3. Bold the header row, add the average formula `=AVERAGE(C2:C17)` in `D1` (label as needed).
4. Apply the two conditional formats on column C as described.
5. Insert a line chart comparing columns B and C across the categories.
