File: ecommerce_order_tracker.xlsx

Sheet "Orders" includes 26 realistic e-commerce orders in columns A-D:
- Column A (OrderID) uses IDs ORD-1001 through ORD-1026.
- Column B (Items) lists the purchased product.
- Column C (Total) contains order totals formatted as currency.
- Column D (Status) mixes Delivered, Pending, Processing, Shipped, and Completed to support later formulas, conditional formatting, and the pivot table.
- Column E (Duration) is pre-labeled but blank so you can apply the =IF(D2="Delivered",5,10) formula during the recording.

Sheets "StatusPivot" and "OrderReport" are already created but empty, so you can build the pivot table, conditional formatting, merged title, helper column F (=IF(D2="Completed","Done","Pending")), and the status pie chart exactly as the task requires.

Use the Orders sheet range A1:E27 as the source for your pivot table on the StatusPivot sheet when you reach that step.
