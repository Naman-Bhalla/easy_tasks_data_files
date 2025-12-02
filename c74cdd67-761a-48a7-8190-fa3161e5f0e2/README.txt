Patient Billing Task Assets
===========================

Files provided:
- PatientBillingData.csv – 30 patient records (PatientID, AdmitDate, DischargeDate, Services, BaseCost, InsuranceRate) with January–May 2024 dates and varied service lines.

Suggested use:
1. Import the CSV into Sheet1 of a new workbook before recording.
2. Apply the formatting, array formulas, dynamic range names, pivot table, and chart exactly as requested in the task prompt.
3. When finished, save the workbook as “PatientBilling.ods”.

Notes:
- BaseCost values are realistic hospital charges between 6,100 and 27,150.
- InsuranceRate values range from 0.15 to 0.90 to ensure the adjusted-bill logic has both low and high coverage scenarios.
- Admit and discharge dates already maintain proper chronology so DATEDIF will return positive day counts.
