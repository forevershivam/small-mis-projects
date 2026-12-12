# Daily Store Performance MIS

Tie store performance and daily cash close into one practical management report.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./10_daily_store_performance_mis.xlsx)

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Daily_Check | 62 calculated rows |
| Daily_Input | 62 synthetic source rows |
| Tender_Log | 62 synthetic source rows |

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Net sales (INR) | 86,43,148 | Gross sales less refunds; tax inclusive |
| Target attainment % | 85.3% | Share across the period |
| Weighted conversion % | 26.0% | Bills / visitors, not average daily rates |
| Tender exception days | 5 | Payments versus daily gross billings |
| Cash exception days | 6 | Drawer count versus expected cash |

## Operating decision

Investigate tender mismatches and cash variances separately, then discuss target misses with the store manager.

## Checks to reproduce

- Non-trading days do not count as missing target.
- Sales and tender reconciliation use the same GST-inclusive basis.
- Cash drops reduce expected closing drawer but do not reduce revenue.

## Data and refresh

All transaction, stock, supplier, pricing and staffing records are synthetic. Where a person name appears, it is an independently shuffled combination, assigned to a fictional ID. No source identity lists or original transactions are bundled. The data folder contains CSV exports of the synthetic inputs. The spreadsheet uses bounded Excel formulas so it stays responsive. Edit the input cells to test the scenario; if adding rows, copy the build formulas and extend report ranges to include those rows. Use Excel 365 to inspect and recalculate the file.

## Workbook improvements

Date-based tender lookups and date mapping controls. Source and calculation tabs start at A1 with row-one headers. The MIS Report has a title, Metric / Value / Meaning table and Next action. Recalculated headline metrics match the original cached results (5 of 5).

## How to use

Open in Excel 365 Desktop. Review MIS Report first, then follow the calculated sheets back to the source data. Original CSVs are in `data/`. Extend fixed formula ranges if adding records. No cached Excel errors were found in the upgraded workbook; Desktop Excel interactivity was not tested.

## Final formatting and verification

Arial 10 pt, 14 pt report title, light-grey headers and no frozen panes. The principal report metrics were independently checked against the supplied CSV inputs. The existing bounded formula logic was retained; this is not a fresh adversarial-input audit.
