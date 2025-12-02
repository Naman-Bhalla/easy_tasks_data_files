This folder provides seed data for the "Transactions.ods" task (finance category).

File: ledger_seed_data.csv
Columns: Trans_ID, Date, Type, Amount, Account, Category, Notes
Rows: 18 realistic ledger entries spanning Q1 2024 with Type limited to Credit/Debit
Date range already stays within 2024. Amounts are between 1,500 and 15,400 to make
it easy to satisfy the required validation rules (>0, < 999,999.99, and < 1,000,000).
Category codes are four-character abbreviations to align with the constraint that
participants must enforce.

Suggested usage for recording the task:
1. Open the CSV in LibreOffice Calc (or copy/paste from any editor).
2. Create a new spreadsheet named "Transactions.ods" and add a sheet called "Ledger".
3. Copy the rows from the CSV into the Ledger sheet before applying the requested
   dropdowns, validations, pivot table, totals, and column chart defined in the task prompt.
4. Use the provided Account and Category values when building the Totals, Report, and
   Visual sheets so the calculated outputs have meaningful data.

No other starter files are required.
