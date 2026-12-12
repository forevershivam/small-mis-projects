# Interview walkthrough

## 45-second answer

I built a fictional electronics store payroll report to practise MIS reporting. It covers 48 employees for November. For each employee, Payroll looks up the salary components and attendance by Employee ID, prorates gross pay by paid days, adds approved overtime and subtracts approved deductions to get net pay. The MIS Report shows total net pay of about ₹12.37 lakh split by department, and three checks: paid days above scheduled days, ID mismatches between Master and Attendance, and a department tie-out. It is a practice model, so it leaves out statutory deductions.

## What to show

1. Start with the MIS Report and say what decision it supports: approve the run only when all checks are zero.
2. Pick EMP001 and trace it: gross ₹33,000 × 25 ÷ 26 = ₹31,730.77, plus 6 OT hours × ₹105 = ₹630, less ₹250 deduction = ₹32,110.77.
3. On a copy, shuffle the Attendance rows and show the totals do not change.
4. On a copy, set one employee's Present Days to 30 and show the paid-day exception appear.

## Formula walkthrough

- **Paid Days:** Present Days + Paid Leave, both pulled from Attendance by Employee ID with `SUMIFS`.
- **Prorated Gross:** `(Basic + HRA + Allowance) × Paid Days ÷ Scheduled Days`, rounded to 2 decimals.
- **OT:** approved OT hours × the employee's OT rate.
- **Net Pay:** `ROUND(Gross + OT − Deductions, 2)`.
- **Control:** CHECK ID if the ID is missing or duplicated in Master or Attendance, CHECK if paid days exceed scheduled days, else OK.
- **Department tie-out:** total net pay minus the four department payouts; non-zero means a department is missing from the report.

## Likely questions

**Why look up by Employee ID instead of row position?** If someone sorts one sheet, row positions stop matching and pay goes to the wrong person without any error. Lookups by ID do not depend on order.

**Why separate gross, OT and deductions?** So the payout can be audited: each part can be checked against its source on its own.

**Does this follow Indian payroll rules?** No. It excludes PF, ESI, professional tax and TDS, and the deductions are flat approved amounts. It is a reporting practice model, not a compliance calculator.

**What would you add next?** Statutory deductions, month-by-month comparison, and a variance check against the previous run.

**What are the limits?** One month, one store, synthetic data, formulas bounded to 48 employees (rows 2 to 49).

## Validation checks

- Employee IDs must match between Employee Master and Attendance, with no duplicates.
- Paid days cannot exceed scheduled days.
- Department payouts add up to total net pay.
- Shuffling Attendance rows leaves totals unchanged.

## Resume line after reviewing and testing the workbook

Developed an Excel MIS workbook for a simulated electronics retailer, testing formula-based reports against source records and documenting exception-handling rules.
