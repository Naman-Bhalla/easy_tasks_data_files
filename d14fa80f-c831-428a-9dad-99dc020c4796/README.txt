Property Portfolio Dataset
==========================

The file `property_portfolio_data.csv` contains 22 investment properties with the following columns:
- Property ID
- Type (Condo, Single-Family, Multi-Family, Retail, Industrial, Mixed-Use, Office)
- Location (city and state)
- Purchase Price (numeric values in USD)
- Current Value (numeric values in USD)
- Rental Income (average monthly income in USD)

Use this dataset inside LibreOffice Calc to complete the instructions:
1. Import the CSV to Sheet2 so that the headers remain in row 1 and the 22 property rows follow.
2. Apply currency formatting to the Purchase Price and Current Value columns and bold the headers.
3. Compute ROI with the formula `((Current Value - Purchase Price) / Purchase Price) * 100` wherever needed (Sheet1 summary or additional column).
4. Build the pivot-style summary on Sheet3 by aggregating average values per Type and calculating the variance between current and purchase averages.
5. Use those aggregated metrics to create the radar chart on Sheet4 comparing property types.
6. Apply conditional formatting (red text) to highlight negative ROI results.

The numbers already include a mix of positive and negative ROI scenarios to demonstrate conditional formatting and chart comparisons.
