# Physical Stock Reconciliation

Reconcile physical shelf counts against a frozen stock snapshot.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./05_physical_stock_reconciliation.xlsx)

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Reconciliation | 64 calculated rows |
| Book Stock | 64 synthetic source rows |
| Count Log | 60 synthetic source rows |

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Counted SKUs | 60 | Excludes missing counts |
| Match rate | 78.3% | Exact matches divided by counted SKUs |
| Not counted | 4 | Awaiting first count |
| Signed value INR | -94,649 | Net shortage or surplus value |
| Absolute exposure INR | 3,46,603 | Gross adjustment exposure |

## Operating decision

Prioritize unmatched rows and high-value variances for a recount.

## Checks to reproduce

- One assigned bin per SKU in this exercise.
- A missing count is not equal to zero units.
- Recount takes precedence when present, including zero.

## Data and refresh

All transaction, stock, supplier, pricing and staffing records are synthetic. Where a person name appears, it is an independently shuffled combination, assigned to a fictional ID. No source identity lists or original transactions are bundled. The data folder contains CSV exports of the synthetic inputs. The spreadsheet uses bounded Excel formulas so it stays responsive. Edit the source input cells to test the scenario. Fixed-size ranges are intentional; when adding records, extend all source checks, build formulas and report ranges together. Sort/filter source records as complete rows, not individual columns. Use Excel 365 to inspect and recalculate the file.

## Upgraded controls

- Book Stock checks unique SKU, valid bin, numeric non-negative integer book units, snapshot date and cost.
- Count Log validates SKU, assigned bin, same-day snapshot and non-negative integer count/recount. A duplicate or invalid count is held, not added to stock totals. A numeric zero recount is a real count.
- Reconciliation uses the valid count by SKU; a recount supersedes the first count. `INPUT REVIEW` and `NOT COUNTED` are separate statuses. Filter or review `VARIANCE` and prioritize absolute value; 13 SKUs need variance review.
- MIS Report shows input exceptions, held SKUs and a status tie-out. Missing/held counts are excluded from variance values.

## Verification

Independent CSV calculation: 60 counted, 47 exact matches, 4 missing, 13 variances, signed value −₹94,649 and absolute exposure ₹346,603. Tested wrong bin (one input exception and one hold) and zero recount (zero final units, variance calculated). Original inputs restored after tests.

**Excel skills:** SUMIF, COUNTIF, COUNTIFS, IF, IFERROR, ISNUMBER, INT, ABS and source-level data validation checks.

## How to use

Open in Excel 365 Desktop, start at MIS Report, then inspect the calculated and source sheets. Source CSV files are unchanged. Formula-engine testing and independent CSV checks were completed; Excel Desktop was not available for interactive testing. The existing four-sheet structure is preserved.
