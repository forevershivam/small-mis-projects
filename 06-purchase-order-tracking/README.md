# Purchase Order Tracking

Build a buyer chase list for outstanding and overdue orders.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./06_purchase_order_tracking.xlsx)

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| PO Status | 52 calculated rows |
| PO Register | 52 synthetic source rows |
| Receipt Log | 47 synthetic source rows |

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Report date | 2025-11-22 | Include receipts up to and including this date |
| Pending units | 264 | After cancellations and accepted receipts |
| Open commitment INR | 71,63,479 | Pending units at PO unit cost |
| Overdue lines | 20 | Open lines past promise date |
| Overdue 8+ days | 12 | Priority supplier chase |
| Overreceipt units | 0 | Units exceeding net order |

## Operating decision

Sort overdue lines by age and open commitment value; assign supplier follow-ups.

## Checks to reproduce

- Count only accepted receipts dated on or before the report date.
- Cancelled units cannot exceed ordered units.
- Overreceipt must be reviewed separately from pending units.

## Data and refresh

All transaction, stock, supplier, pricing and staffing records are synthetic. Where a person name appears, it is an independently shuffled combination, assigned to a fictional ID. No source identity lists or original transactions are bundled. The data folder contains CSV exports of the synthetic inputs. The spreadsheet uses bounded Excel formulas so it stays responsive. Edit the source input cells to test the scenario. Fixed-size ranges are intentional; when adding records, extend all source checks, build formulas and report ranges together. Sort/filter source records as complete rows, not individual columns. Use Excel 365 to inspect and recalculate the file.

## Upgraded controls

- PO Register checks unique line IDs, dates, integer quantities, cost and cancellation bounds.
- Receipt Log checks unique GRN ID, valid PO link, receipt date, delivered = accepted + rejected, and a reason for rejected units.
- PO Status counts valid accepted receipts on or before the report date. Future PO lines are excluded; invalid POs and overreceipts receive distinct statuses. Invalid receipts are excluded and surfaced as exceptions, so resolve exceptions before relying on pending units.
- MIS Report adds receipt/PO input exceptions, accepted receipt tie-out, future order and overreceipt counts. Review overdue lines in PO Status.
- Cancellation quantities are a current snapshot, not date-stamped events. Changing the report date does not reconstruct historical cancellations.

## Verification

Independent CSV calculation at 22 November 2025: 264 pending units, ₹7,163,479 commitment, 20 overdue lines. Invalid receipt balance and excess cancellation tests flagged the source records. Original inputs restored after testing.

**Excel skills:** SUMIFS, COUNTIF, COUNTIFS, VLOOKUP, IF, IFERROR, MAX, INT and date-based reporting.

## How to use

Open in Excel 365 Desktop, start at MIS Report, then inspect the calculated and source sheets. Source CSV files are unchanged. Formula-engine testing and independent CSV checks were completed; Excel Desktop was not available for interactive testing. The existing four-sheet structure is preserved.
