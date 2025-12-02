School Timetable Planner Assets
================================

Files provided
--------------
1. school_timetable_planner.xlsx – workbook containing the required base data.
   - "Classes" sheet: 25 records with Class ID (CLS-### pattern), Subject, Duration (45–90 minutes stored as mm:ss), Date (between 2024-09-02 and 2024-12-18), and Level (Primary or Secondary).
   - "Subjects" sheet: 8 subject listings with teacher assignments that can drive dropdowns.
   - "Schedule" sheet: Title banner plus guidance/legend area so you know where to place the pivot summary and Gantt-style chart requested in the task instructions.

Usage notes
-----------
- Build data validation lists by referencing the Subjects sheet for the Subject dropdown and a custom Primary/Secondary list for Level. Durations longer than 60 are already marked Secondary to help you test the rule.
- The Classes table already uses khaki headers and CLS formatting so you can focus on adding input checks, error alerts, and calculated visuals.
- Use the Dates and Duration columns to drive the Gantt-style visualization on the Schedule sheet. The legend on that sheet suggests color mapping by level.
