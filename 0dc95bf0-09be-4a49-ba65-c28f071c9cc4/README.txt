Task: Use LibreOffice Calc to build the "Sports_Stats.ods" workbook described in the provided prompt.

Provided data file: "sports_team_stats_data.csv"
- Columns: Player Name, Team, Points Scored, Games Played, Ranking.
- Contains 14 rows. Carter Hughes has 0 games played so you can test the IF logic for the Average Points column.

Suggested workflow for the recording:
1. Start a new Calc document and enter the specified column headers on Sheet1.
2. Copy/paste or import the rows from the CSV file so the numeric fields remain as numbers.
3. Enter the Average Points formula in E2 as instructed (`=IF(D2=0,0,D2/C2)`), then autofill down to row 15.
4. Complete the ranking column using the provided values if needed, then sort by Team (ascending) and Average Points (descending).
5. Apply a filter so only players with Games Played >= 5 remain visible.
6. Insert the pie chart titled "Points by Team" using Points Scored per Team, and bold the Team column header/entries as required.
7. Add Sheet2 and use `SUMIF` to total Points Scored per team using the Sheet1 data.
8. Save the finished workbook in this folder as `Sports_Stats.ods`.

These steps ensure the recording follows the dataset instructions while relying on consistent source data.
