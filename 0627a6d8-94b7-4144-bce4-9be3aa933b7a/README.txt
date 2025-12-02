Dataset notes for task 0627a6d8-94b7-4144-bce4-9be3aa933b7a
===========================================================

File: SuppliersData.csv
Rows: 28 suppliers (SUP-001 through SUP-028)
Columns: SupplierID, Cost per Unit, Quantity Ordered, Transport Cost, Location

How to use:
- Paste the five columns into the "Suppliers" sheet, keeping "Location" in column E so you can set up Location pivots later.
- Build the "Total Cost" column in Excel/Calc with the formula Cost per Unit * Quantity Ordered + Transport Cost (matches the task requirement for cell F2 downward).
- Column H in the prompt is meant for a Domestic/International label. Use the Location column to decide:
  * Domestic suppliers: SUP-001 through SUP-014 (all located in the United States).
  * International suppliers: SUP-015 through SUP-028 (Canada, Mexico, Brazil, Europe, and Asia-Pacific cities).
- The cost/quantity values are chosen to ensure you will see totals below 10k, between 10k-20k, and above 20k when you apply the conditional formatting in the "Analysis" sheet.

You can now proceed with the formatting, pivot table, and chart instructions directly from this data.
