Inventory Management Task Resources
==================================

File: inventory_management_seed.xlsx
- Sheet1 already lists 22 raw materials with the required columns (Material Code, Supplier, Stock Quantity, Unit Cost, Reorder Level).
- Column F is intentionally blank so you can apply the array formula =C2:C23*D2:D23*(1-IF(E2:E23<0.1,0.05,0)) as instructed.
- The supplier names repeat so you can aggregate them easily with SUMPRODUCT and in the pivot table.

Open this workbook in Excel or Google Sheets and continue with the task steps: build the array formula, Supplier Aggregation sheet, pivot table-based Reorder Alerts sheet, and the requested charts and formatting.
