Energy Tracker Task Resources
==============================

Files
-----
1. consumption_entries.csv — Source rows for Consumption sheet.
2. units_reference.csv — Canonical energy types for Units sheet dropdown (use column A or copy into Units!P2:P8).

Usage Notes
-----------
- Enter the 25 records from consumption_entries.csv into Consumption!A2:D26 before adding formulas.
- Reading_Date values already fall within 2024; keep the same format (MM/DD/YYYY) for validation.
- Meter_ID values are exactly nine characters; retain the ID style when enforcing the length rule.
- After populating the data, apply the required validations, formulas, pivot, chart, and formatting per the task brief.
- Units_reference also lists every energy type needed for the dropdown range Units!P2:P8; you can sort by Dropdown_Order if desired.
