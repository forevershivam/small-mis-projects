# Employee Payroll MIS

Reconcile one November payroll run for a single electronics store.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram. Payroll month: November 2025. 48 employees in 4 departments (Sales, Receiving, Cash Desk, Service), 26 scheduled days each.

[Download the Excel workbook](./02_employee_payroll_mis.xlsx) • [Interview guide](./INTERVIEW.md) • [LinkedIn draft](./LINKEDIN-DRAFT.md) • [Audit notes](./AUDIT.md)

![Report preview](./preview.png)

## How to use

1. Open the workbook in Excel 365 and start on **MIS Report** for department payouts and checks.
2. To trace one employee, find the row on **Payroll**, then look up the same Employee ID on **Employee Master** (salary components) and **Attendance** (days, overtime, deductions).
3. To test a scenario, change a value on Employee Master or Attendance (on a copy) and watch Payroll and the report update.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Department payouts, exceptions and tie-out checks |
| Payroll | 48 calculated rows, one per employee |
| Employee Master | 48 synthetic source rows: department, salary components, OT rate |
| Attendance | 48 synthetic source rows: scheduled, present and leave days, approved OT hours, deductions |

## Data dictionary

| Column | Meaning |
|---|---|
| Scheduled Days | Working days in the month the employee was expected to work |
| Present Days + Paid Leave | Paid Days |
| Prorated Gross INR | (Basic + HRA + Allowance) × Paid Days ÷ Scheduled Days, rounded to 2 decimals |
| OT INR | Approved OT hours × OT rate per hour |
| Deductions INR | Approved deduction from Attendance |
| Net Pay INR | Prorated Gross + OT − Deductions |
| Control | OK, CHECK (paid days above scheduled days) or CHECK ID (ID missing or duplicated) |

## Skills covered

`SUMIFS`, `SUMIF`, `COUNTIF`, `INDEX` / `MATCH`, `IFERROR`, `ROUND`, nested `IF`, ID-based lookups that do not depend on row order, and control checks with a department tie-out.

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Employees | 48 | Prepared payroll rows |
| Total net pay INR | 12,36,724.21 | Gross plus approved OT less deductions |
| Sales net pay INR | 3,01,034.14 | Department payout |
| Receiving net pay INR | 3,05,834.93 | Department payout |
| Cash Desk net pay INR | 3,16,721.91 | Department payout |
| Service net pay INR | 3,13,133.23 | Department payout |
| Paid-day exceptions | 0 | Paid days above scheduled days |
| ID mismatches | 0 | IDs missing or duplicated in Master or Attendance |
| Department tie-out | 0.00 | Total less department payouts |

## Operating decision

Review departmental payout and resolve paid-day and ID exceptions before approving the simulated run.

## Checks to reproduce

- Employee IDs must match between Employee Master and Attendance, with no duplicates.
- Paid days cannot exceed scheduled days.
- Department payouts must add up to the total.
- Sort or shuffle the Attendance rows: the totals should not change.
- This practice model excludes statutory deductions (such as PF, ESI, professional tax and TDS) and is not a compliance calculator.

## Data and refresh

All employee, attendance and pay records are synthetic, and names are fictional. The `data/` folder contains CSV exports of the two input sheets. Formulas are bounded (rows 2 to 49) so the workbook stays responsive. If you add employees, copy the Payroll formulas down and extend the ranges in MIS Report. A new department needs its own line on MIS Report; the Department tie-out will turn non-zero until it is added. Use Excel 365 to inspect and recalculate the file.

The supplied CSVs and saved report values were cross-checked for publication. Live recalculation in desktop Excel and compatibility with other spreadsheet apps were not independently tested.
