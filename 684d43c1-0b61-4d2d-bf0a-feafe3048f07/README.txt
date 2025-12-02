Research Project Progress Tracker Assets
========================================

Files provided:
1. research_tracker_input.xlsx – Sheet `TaskInputs` lists the 25 foundational tasks described in the prompt. Columns include Task ID, project phase, hours spent so far, current status (Complete/In Progress), and the original hard start date for each activity.

How to use in the recording task:
- Paste or link the rows from `TaskInputs` into your new `Tasks` sheet before applying formulas.
- Column E (Days Since Start) should use `=TODAY() - <Start Date>` for each row. Rows T-124 and T-125 have 2026 start dates so `COUNTIFS(E:E,"<-30")` in cell I3 will return a meaningful "phases at risk" total once your formulas are set up.
- Column F (Completion %) can follow the prompt exactly: `=IF(D2="Complete",1,0)*100`.
- Use the Status and Phase columns to build the pivot table in `ResearchReport!A3`, then base the stacked status chart (around K3) on that pivot output.
- The start dates offer a natural sequencing for the Gantt-style hours chart requested near D3.

The dataset is intentionally varied so you can demonstrate conditional formatting (>80% completion in blue), pivoting by phase/status with SUM of hours, and the COUNTIFS risk metric.
