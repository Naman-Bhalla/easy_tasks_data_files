agriculture_yields.ods helper data
===================================

Overview
--------
The workbook contains the raw data needed to complete the "agriculture_yields.ods" task. 
Use it as the starting point for building formulas, pivots, formatting, and the yield trend chart described in the prompt.

Sheet details
-------------
1. Fields
   - Columns: Field ID, Soil Type, Area (acres)
   - 20 unique fields with realistic soil classifications and acreage figures between 40 and 95 acres.
2. Crops
   - Columns: Crop ID, Field ID, Yield (tons), Price Per Ton
   - 20 crop records tied to the Field IDs above with varied yields (31–56 tons) and market prices.
3. Agri_Analysis
   - Columns: Field ID, Crop ID, Soil Type, Season, Yield (tons), Price Per Ton
   - Seasons are stored as ISO-style dates (YYYY-MM-DD) so they can be reformatted into any date display once opened.
   - Profit column is intentionally omitted so it can be created with the required formula: Yield * Price Per Ton - 100.

Next steps for the recording task
---------------------------------
- In Agri_Analysis, create the Profit column with the fixed-cost subtraction and apply green formatting for positive values.
- Format the Season column with a date style (e.g., "MMM YYYY").
- Build a pivot that shows the average Yield by Soil Type (columns already present for convenience).
- Insert a trend line chart visualizing Yield across Field ID and title it "Yield Trends".
