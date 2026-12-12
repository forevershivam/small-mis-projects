# Stock Replenishment MIS

Convert 28 days of demand, inventory position and lead times into pack-rounded buy suggestions.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./08_stock_replenishment_mis.xlsx)

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Buy_Plan | 64 calculated rows |
| SKU_Policy | 64 synthetic source rows |
| Demand_28D | 1792 synthetic source rows |

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| SKUs to buy | 11 | Triggered after inbound and reservations |
| Suggested units | 435 | Pack-rounded buy quantity |
| Budget estimate (INR) | 1,03,15,120 | Before tax and freight |
| Zero-demand SKUs | 4 | Examine ranging before adding inventory |

## Operating decision

Review replenishment spend alongside slow/no-demand SKUs before placing orders.

## Checks to reproduce

- Demand horizon includes zero-demand days.
- Only valid inbound is included in the source.
- Suggested buy quantities respect pack multiples.

## Data and refresh

All transaction, stock, supplier, pricing and staffing records are synthetic. Where a person name appears, it is an independently shuffled combination, assigned to a fictional ID. No source identity lists or original transactions are bundled. The data folder contains CSV exports of the synthetic inputs. The spreadsheet uses bounded Excel formulas so it stays responsive. Edit the input cells to test the scenario; if adding rows, copy the build formulas and extend report ranges to include those rows. Use Excel 365 to inspect and recalculate the file.

## Workbook improvements

Demand-to-SKU mapping checks and existing 28-day pack rounding model. Source and calculation tabs start at A1 with row-one headers. The MIS Report has a title, Metric / Value / Meaning table and Next action. Recalculated headline metrics match the original cached results (4 of 4).

## How to use

Open in Excel 365 Desktop. Review MIS Report first, then follow the calculated sheets back to the source data. Original CSVs are in `data/`. Extend fixed formula ranges if adding records. No cached Excel errors were found in the upgraded workbook; Desktop Excel interactivity was not tested.

## Final formatting and verification

Arial 10 pt, 14 pt report title, light-grey headers and no frozen panes. The principal report metrics were independently checked against the supplied CSV inputs. The existing bounded formula logic was retained; this is not a fresh adversarial-input audit.
