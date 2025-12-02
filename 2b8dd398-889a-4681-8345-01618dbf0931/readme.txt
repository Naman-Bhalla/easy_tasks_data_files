Dataset support for task 2b8dd398-889a-4681-8345-01618dbf0931
===========================================================

Files provided:
1. employee_tracker_data.csv
   - 28 employee records intended for placement in Sheet1 rows 5-32.
   - Columns include employee ID, base salary (column B target), department, hire date (column D target with 2020-2024 dates), employment status (column E target with the required "Active/On Leave/Terminated" values), base bonus (column F target), validated salary (column G target for the custom validation), and years of experience for the scatter chart.
   - Base bonuses are set at 5,600-6,750 so the validation formula requirement (>=5000) can succeed, and salaries sit within ~10% of the bonus amounts.

2. turnover_by_month.csv
   - 12 months of turnover metrics for building the Sheet3 bar chart (A1:D14 range) with Terminations, Resignations, and New Hires columns aligned to the instructions.

Usage tips:
- Paste the employee table so that the header row lines up with row 4 (e.g., paste starting at A4) which leaves data rows occupying 5-32 for the various validations/conditional formats.
- Use the Years Experience column from the employee dataset for the "Salary vs Experience" scatter chart against either Base Salary (column B) or Validated Salary (column G).
- The turnover dataset can be pasted onto Sheet3 starting at A1 to match the requested chart placement.
