LibreOffice Calc Inventory Task Resources
========================================

Files included
--------------
1. inventory_data.csv – Source data with 22 inventory records (IDs, names, categories, reorder points, stock levels, sale prices).

How to use during recording
---------------------------
1. Open LibreOffice Calc and import or copy the data from inventory_data.csv into a sheet named "Inventory".
2. Arrange the columns so that Stock Level is in column E and Sale Price is in column F to match the provided SUMPRODUCT formula.
3. Ensure rows 2–23 contain the 22 product records exactly as provided.
4. Create a "Calculations" sheet:
   - In cell A1 reference back to the Inventory sheet (e.g., =Inventory.A1).
   - Use cell E5 for total stock value with =SUMPRODUCT(Inventory.E$2:E$23, Inventory.F$2:F$23).
   - Reserve cells G10:G20 for IF-based low-stock messages comparing each item’s stock level to its reorder point.
5. Build an "Analytics" sheet:
   - Merge A1:C1 for the title, apply bold text.
   - Insert a pivot table in B1:E15 that groups by Category, sums stock levels, and averages sale prices.
   - Add thick red borders around the pivot range.
   - Create a bar chart in G1:H15 using the pivot totals, title it "Stock Summary", and set the Clothing series color to green.

This setup gives you everything needed to follow the task prompt precisely during the screen recording.
