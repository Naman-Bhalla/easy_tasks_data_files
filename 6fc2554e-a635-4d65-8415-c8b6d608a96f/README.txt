Inventory Stock & Reorder Task Assets
====================================

Files provided:
1. stock_data_source.csv – Contains the 28 required rows (14 items across the North Hub and South Hub warehouses) with the fields Item, Warehouse, CurrentStock, ReorderPoint, and DaysUntilReorder.

How to use:
- Open the CSV (or import it into Excel) to populate your StockData sheet exactly as described in the task prompt. The headers already match the required column names.
- Use these values when building out the ReorderSheet formulas, totals, conditional formats, pivot tables, and stacked column chart requested in the task instructions.

Notes:
- Several warehouse/item combinations already fall below their reorder points so your IF logic and conditional formatting will have realistic “reorder needed” cases to highlight.
- CurrentStock, ReorderPoint, and DaysUntilReorder are whole numbers to simplify integer formatting in the finished workbook.
