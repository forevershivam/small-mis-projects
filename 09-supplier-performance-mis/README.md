# Supplier Performance MIS

Score suppliers for on-time, in-full accepted receipts and quality at a fixed review date.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./09_supplier_performance_mis.xlsx)

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Line_Check | 120 calculated rows |
| PO_Lines | 120 synthetic source rows |
| Receipts | 113 synthetic source rows |

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Due non-cancelled lines | 91 | OTIF sample size; as of 16 March 2025 |
| Overall OTIF % | 44.0% | Share; pass = complete by due date |
| Rejected units | 12 | Quality issues by review date |
| SUP-01 OTIF % | 33.3% | Share; N/A means no due lines |
| SUP-02 OTIF % | 40.0% | Share; N/A means no due lines |
| SUP-03 OTIF % | 35.7% | Share; N/A means no due lines |
| SUP-04 OTIF % | 33.3% | Share; N/A means no due lines |
| SUP-05 OTIF % | 25.0% | Share; N/A means no due lines |
| SUP-06 OTIF % | 42.9% | Share; N/A means no due lines |
| SUP-07 OTIF % | 42.9% | Share; N/A means no due lines |
| SUP-08 OTIF % | 70.0% | Share; N/A means no due lines |

## Operating decision

Review poor OTIF only alongside line counts; separately investigate quality rejects.

## Checks to reproduce

- Cancelled or future-due lines stay out of OTIF.
- Split receipts count only when accepted by original due date.
- Rejected units remain outside accepted totals.

## Data and refresh

All transaction, stock, supplier, pricing and staffing records are synthetic. Where a person name appears, it is an independently shuffled combination, assigned to a fictional ID. No source identity lists or original transactions are bundled. The data folder contains CSV exports of the synthetic inputs. The spreadsheet uses bounded Excel formulas so it stays responsive. Edit the input cells to test the scenario; if adding rows, copy the build formulas and extend report ranges to include those rows. Use Excel 365 to inspect and recalculate the file.

## Workbook improvements

Editable review date and receipt mapping checks. Source and calculation tabs start at A1 with row-one headers. The MIS Report has a title, Metric / Value / Meaning table and Next action. Recalculated headline metrics match the original cached results (11 of 11).

## How to use

Open in Excel 365 Desktop. Review MIS Report first, then follow the calculated sheets back to the source data. Original CSVs are in `data/`. Extend fixed formula ranges if adding records. No cached Excel errors were found in the upgraded workbook; Desktop Excel interactivity was not tested.

## Final formatting and verification

Arial 10 pt, 14 pt report title, light-grey headers and no frozen panes. The principal report metrics were independently checked against the supplied CSV inputs. The existing bounded formula logic was retained; this is not a fresh adversarial-input audit.
