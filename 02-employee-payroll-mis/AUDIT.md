# Audit and change log: Project 02

Audited 12 December 2026. Total and department net pay were recalculated independently from the CSV files and matched the workbook exactly (₹12,36,724.21 total).

## Issues found and fixed

| # | Issue | Fix |
|---|---|---|
| 1 | Prorated Gross INR was formatted as a percentage, so ₹31,730.77 would display as 3173077.0%. | Changed to rupee format. |
| 2 | Payroll joined Attendance and Employee Master by row position, not Employee ID (only name and department used lookups). Sorting either sheet would silently misassign pay. | All values now come from ID-based `SUMIFS` / `INDEX` / `MATCH`. Tested: shuffling Attendance leaves totals unchanged. |
| 3 | The README said IDs must match the master, but nothing in the workbook checked it. Only paid days above scheduled days was checked. | Added Control value CHECK ID (missing or duplicated ID) and an **ID mismatches** metric. |
| 4 | No check that department payouts add up to the total. | Added **Department tie-out**. |
| 5 | Payroll IDs were typed in separately from the master list. | Payroll IDs now come from Employee Master. |
| 6 | MIS Report showed "48." and "0." (extra dot from the number format). | Number format changed to `#,##0`. |
| 7 | Stray "x" in cell A2, banner rows and an empty column A on every sheet. | Removed. Every table starts at A1 with its header in row 1. |
| 8 | README data note was copied from other projects and mentioned stock and suppliers. | README rewritten for this project. |

Tests run on copies: shuffled Attendance rows (totals unchanged); one ID changed, one employee set to 30 paid days, one department renamed (ID mismatches 1, paid-day exceptions 1, tie-out ₹33,526).

## Known limits (documented, not changed)

- No statutory deductions (PF, ESI, professional tax, TDS); deductions are flat approved amounts.
- One month, one store, synthetic data.
- Formulas stop at row 49 (48 employees). A new department needs its own line on MIS Report.
- Proration uses scheduled working days, not calendar days.

## Files in this folder

`02_employee_payroll_mis.xlsx`, `README.md`, `INTERVIEW.md`, `LINKEDIN-DRAFT.md`, `portfolio.json`, `preview.png`, `AUDIT.md`, `data/employee_master.csv`, `data/attendance.csv`

## Publication cross-check

The 48 employee and 48 attendance rows match the workbook. The name column is labelled “Fictional Name” in the CSV and “Name” in Excel. Net pay independently reconciles to INR 1,236,724.21. The supplied workbook and CSV bytes are unchanged. No saved cell errors were found; this check did not recalculate the workbook in desktop Excel.
