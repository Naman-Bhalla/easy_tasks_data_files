Production Training Input
=========================

Files
-----
1. production_training_input.xlsx
   - Sheet `Production_Source` holds the 24 required batches with Line, Units Produced, Defects, Shift, and Date columns (Feb–Nov 2023).
   - Sheet `Notes` reminds the operator how to use the data.

How to Use
----------
- Open the workbook and copy the `Production_Source` data into your new `Production` sheet.
- Extend the table with columns I–L for Yield Rate, Efficiency Band, Waste Cost, and Downtime Flag using the formulas described in the prompt.
- Reference the same data when building the FILTER-driven `Quality_Control` sheet and the pivot/chart on `Yield_Trends`.
- Keep the provided batch IDs and dates so your totals match the scenario.
