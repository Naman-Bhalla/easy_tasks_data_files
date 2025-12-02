File: patient_outcome_source.xlsx
Sheet: Data
Rows: 28 records (P001-P028) covering four recurring treatment programs with weekly follow-ups (July–August 2024).

Columns:
- Patient ID: Unique IDs for each encounter.
- Treatment: Program names used later for pivots/charts.
- Cost: Total billed amount per visit (mix of values above/below 5,000 for conditional border logic).
- Outcome Score: 0-100 scale for patient progress (spread ensures Low/Medium/High outputs when you add the risk formula in column G).
- Follow-up Date: Scheduled review dates (use for chart timeline and stacked columns).
- Care Stage: Context field in case you need extra grouping (optional for the prompt).
- Risk Level: Reserved column for the required formula (=IF(D2<50,"Low",IF(D2<=75,"Medium","High"))). Currently blank so you can populate it during the recording.

Suggested workflow when executing the task:
1. Create the Cover sheet first and merge A1:E1 for the title.
2. Use the Data sheet as provided; add the Risk Level formula in G2 and fill down through G29.
3. Apply the conditional border rule to Cost (column C) for amounts over 5,000.
4. Build the pivot table on the Summary sheet (A1-C10) grouping by Treatment and summing Cost.
5. Reuse the Follow-up Date series to create a stacked column chart (Charts!A2-D18) that compares treatment cost trends over time.
6. Create a small frequency table of the new Risk Level values to feed the pie chart (Charts!F2-I18).

All fields contain moderately realistic healthcare financial data so you can focus on showcasing the Excel skills in the prompt.
