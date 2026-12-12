# Supplier Performance MIS

Score suppliers for on-time, in-full accepted receipts and quality at a fixed review date.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./09_supplier_performance_mis.xlsx)

## How to use

Open in Excel 365 and start on **MIS Report**. Set the review date and check mapping exceptions in **MIS Report**. Compare overall and supplier OTIF. In **Line_Check**, review `Fail` rows and trace split deliveries in **Receipts**; assess quality rejects separately.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Line_Check | 120 calculated rows |
| PO_Lines | 120 synthetic source rows |
| Receipts | 113 synthetic source rows |

## Data dictionary

| Sheet | Column | Meaning |
|---|---|---|
| PO_Lines | PO Line / Original Due Date | Order-line key and performance deadline. |
| PO_Lines | Ordered Qty / PO Status | Quantity to fulfill and whether the line was cancelled. |
| Receipts | Accepted Qty / Rejected Qty | Usable and rejected units per delivery. |
| Line_Check | Accepted By Due | Units accepted by the earlier of original due date and review date. |
| Line_Check | Accepted At Review / Rejected At Review | Units accepted or rejected through the selected review date. |
| Line_Check | OTIF Status | Due non-cancelled lines pass if accepted units by the original due date cover ordered units. |

## Skills covered

SUMIFS, COUNTIF, COUNTIFS, IFERROR, IF, MIN and as-of date filtering.

## Sample results

Values below are saved in the workbook’s **MIS Report**.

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
| Review date | 2025-03-16 | Edit to change the reporting cut-off. |
| Receipt mapping exceptions | 0 | Receipt rows without exactly one PO line. |

## Operating decision

Review poor OTIF only alongside line counts; separately investigate quality rejects.

## Checks to reproduce

- Cancelled or future-due lines stay out of OTIF.
- Split receipts count only when accepted by original due date.
- Rejected units remain outside accepted totals.

## Workbook controls

Editable review date and receipt mapping checks.

## Data and refresh

The records are synthetic. The `data/` folder contains CSV exports of the input sheets. Filter or sort complete records, not individual columns. When adding rows, extend the affected input checks, calculation formulas and report ranges together. Live interaction in Excel Desktop was not independently tested.
