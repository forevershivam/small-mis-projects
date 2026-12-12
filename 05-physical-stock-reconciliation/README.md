# Physical Stock Reconciliation

Reconcile physical shelf counts against a frozen stock snapshot.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./05_physical_stock_reconciliation.xlsx)

## How to use

Open in Excel 365 and start on **MIS Report**. Check the match rate and source exceptions; then filter `INPUT REVIEW`, `NOT COUNTED` and `VARIANCE` in **Reconciliation**. Trace a SKU to **Book Stock** and **Count Log**. On a copy, try a zero recount; zero is a real count.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Reconciliation | 64 calculated rows |
| Book Stock | 64 synthetic source rows |
| Count Log | 60 synthetic source rows |

## Data dictionary

| Sheet | Column | Meaning |
|---|---|---|
| Book Stock | Snapshot Date / Book Units | Date and units in the system inventory snapshot. |
| Count Log | First Count / Recount | Valid recount takes priority, even if zero. |
| Reconciliation | Unit Variance | Final valid count less book units. |
| Reconciliation | Signed Value INR / Absolute Value INR | Net adjustment and its magnitude. |
| Reconciliation | Status | Exact match, variance, no count or held source data. |

## Skills covered

SUMIF, COUNTIF, COUNTIFS, IF, IFERROR, ISNUMBER, INT, ABS and source-level data validation checks.

## Sample results

Values below are saved in the workbook’s **MIS Report**.

| Metric | Result | Meaning |
|---|---:|---|
| Counted SKUs | 60 | Excludes missing counts |
| Match rate | 78.3% | Exact matches divided by counted SKUs |
| Not counted | 4 | Awaiting first count |
| Signed value INR | −₹94,649 | Net shortage or surplus value |
| Absolute exposure INR | ₹3,46,603 | Gross adjustment exposure |
| Count input exceptions | 0 | Duplicate SKU, invalid count, bin or snapshot date mismatch. |
| Book input exceptions | 0 | Invalid master record or duplicate SKU. |
| SKUs on input hold | 0 | Excluded from variance calculations until corrected. |
| Variance SKUs | 13 | Recount and review these SKUs. |
| SKU status tie-out | 0 | Must be zero: counted + not counted + on hold. |

## Operating decision

Prioritize unmatched rows and high-value variances for a recount.

## Checks to reproduce

- One assigned bin per SKU in this exercise.
- A missing count is not equal to zero units.
- Recount takes precedence when present, including zero.

## Workbook controls

- Book Stock checks unique SKU, valid bin, numeric non-negative integer book units, snapshot date and cost.
- Count Log validates SKU, assigned bin, same-day snapshot and non-negative integer count/recount. A duplicate or invalid count is held, not added to stock totals. A numeric zero recount is a real count.
- Reconciliation uses the valid count by SKU; a recount supersedes the first count. `INPUT REVIEW` and `NOT COUNTED` are separate statuses. Filter or review `VARIANCE` and prioritize absolute value; 13 SKUs need variance review.
- MIS Report shows input exceptions, held SKUs and a status tie-out. Missing/held counts are excluded from variance values.

## Verification

Independent CSV calculation: 60 counted, 47 exact matches, 4 missing, 13 variances, signed value −₹94,649 and absolute exposure ₹3,46,603. Tested wrong bin (one input exception and one hold) and zero recount (zero final units, variance calculated). Baseline inputs restored after tests.

## Data and refresh

The records are synthetic. The `data/` folder contains CSV exports of the input sheets. Filter or sort complete records, not individual columns. When adding rows, extend the affected input checks, calculation formulas and report ranges together. Live interaction in Excel Desktop was not independently tested.
