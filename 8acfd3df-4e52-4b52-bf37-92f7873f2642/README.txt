Employee Performance Dashboard Seed Data
========================================

File: employee_performance_dashboard_seed.xlsx
Sheet: EmployeeData
Rows: 30 employees plus header row

Column layout (A-J):
A) Employee Name
B) Employee ID
C) Department
D) Hire Date (YYYY-MM-DD)
E) Salary (USD)
F) Performance Score (scale of 1-10, decimals included)
G) Bonus (USD)
H) Tenure (Years at company)
I) Bonus Eligibility (leave blank to enter =IF(AND(H2>5, F2>=8), "Eligible", "Not Eligible"))
J) Salary Adjusted (leave blank to enter =ROUND(G2 * 1.05, 0) per instructions)

Use these base fields to build the comprehensive LibreOffice Calc dashboard: merge the title across A1:H1, apply conditional formatting on Performance Score, compute AVERAGEIFS for department summaries, and create the DeptSummary and Analysis sheets with the required pivot table and charts.
