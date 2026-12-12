# Purchase Order Tracking

Build a buyer chase list for outstanding and overdue orders.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./06_purchase_order_tracking.xlsx)

## How to use

Open in Excel 365 and start on **MIS Report**. Set the report date in **MIS Report** and check the receipt tie-out. In **PO Status**, filter `OVERDUE`; rank by days overdue and open commitment. Trace a line to **PO Register** and **Receipt Log**.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| PO Status | 52 calculated rows |
| PO Register | 52 synthetic source rows |
| Receipt Log | 47 synthetic source rows |

## Data dictionary

| Sheet | Column | Meaning |
|---|---|---|
| PO Register | PO Line ID / Promised Date | Order-line key and date used to identify overdue lines. |
| PO Register | Cancelled Units | Units cancelled in the current snapshot, not dated events. |
| Receipt Log | Accepted Units / Rejected Units | Only accepted units reduce open units. |
| PO Status | Accepted As Of | Valid accepted receipts through the report date. |
| PO Status | Pending Units / Open Commitment INR | Remaining open units and their cost; track overreceipts separately. |

## Skills covered

SUMIFS, COUNTIF, COUNTIFS, VLOOKUP, IF, IFERROR, MAX, INT and date-based reporting.

## Sample results

Values below are saved in the workbook’s **MIS Report**.

| Metric | Result | Meaning |
|---|---:|---|
| Report date | 2025-11-22 | Include receipts up to and including this date |
| Pending units | 264 | After cancellations and accepted receipts |
| Open commitment INR | ₹71,63,479 | Pending units at PO unit cost |
| Overdue lines | 20 | Open lines past promise date |
| Overdue 8+ days | 12 | Priority supplier chase |
| Overreceipt units | 0 | Units exceeding net order |
| Receipt input exceptions | 0 | Duplicate GRN, invalid PO link, date or receipt quantities. |
| PO input exceptions | 0 | Invalid PO ID, dates, costs or cancelled units. |
| Accepted receipt tie-out | 0 | Must be zero: valid accepted receipts versus PO allocation. |
| Future PO lines | 0 | Order date after selected report date. |
| Overreceived lines | 0 | Review excess accepted units. |

## Operating decision

Sort overdue lines by age and open commitment value; assign supplier follow-ups.

## Checks to reproduce

- Count only accepted receipts dated on or before the report date.
- Cancelled units cannot exceed ordered units.
- Overreceipt must be reviewed separately from pending units.

## Workbook controls

- PO Register checks unique line IDs, dates, integer quantities, cost and cancellation bounds.
- Receipt Log checks unique GRN ID, valid PO link, receipt date, delivered = accepted + rejected, and a reason for rejected units.
- PO Status counts valid accepted receipts on or before the report date. Future PO lines are excluded; invalid POs and overreceipts receive distinct statuses. Invalid receipts are excluded and surfaced as exceptions, so resolve exceptions before relying on pending units.
- MIS Report adds receipt/PO input exceptions, accepted receipt tie-out, future order and overreceipt counts. Review overdue lines in PO Status.
- Cancellation quantities are a current snapshot, not date-stamped events. Changing the report date does not reconstruct historical cancellations.

## Verification

Independent CSV calculation at 22 November 2025: 264 pending units, ₹71,63,479 commitment, 20 overdue lines. Invalid receipt balance and excess cancellation tests flagged the source records. Baseline inputs restored after testing.

## Data and refresh

The records are synthetic. The `data/` folder contains CSV exports of the input sheets. Filter or sort complete records, not individual columns. When adding rows, extend the affected input checks, calculation formulas and report ranges together. Live interaction in Excel Desktop was not independently tested.
