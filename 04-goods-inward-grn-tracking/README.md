# Goods Inward & GRN Tracking

Verify dock receipts and isolate damaged or disputed units.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram. 52 purchase order lines placed in October and November 2025 with 10 suppliers, and 47 goods receipt notes (GRNs) recorded at the dock between 14 October and 2 December 2025. A GRN is the document that records what actually arrived against a PO line.

[Download the Excel workbook](./04_goods_inward_grn_tracking.xlsx) • [Interview guide](./INTERVIEW.md) • [LinkedIn draft](./LINKEDIN-DRAFT.md) • [Audit notes](./AUDIT.md)

![Report preview](./preview.png)

## How to use

1. Open the workbook in Excel 365 and start on **MIS Report** for dock totals, checks and open order units.
2. On **Inward Check**, filter Review Status for REJECTED UNITS to see each damaged receipt, its reason and its value.
3. On **PO Status**, filter Status for Partial or Not received to see which PO lines still have units to come.
4. To test a scenario, change a value on GRN Log (on a copy) and watch the report update.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Dock totals, checks and open order units |
| Inward Check | 47 calculated rows, one per GRN: unit balance, reason, rejected value and review status |
| PO Status | 52 calculated rows, one per PO line: ordered, delivered, accepted, open units and status |
| PO Lines | 52 synthetic source rows |
| GRN Log | 47 synthetic source rows |

## Data dictionary

| Column | Meaning |
|---|---|
| Delivered Units | Units that physically arrived at the dock |
| Accepted Units | Units that passed inspection and can be posted to stock |
| Rejected Units | Units refused, for example damaged cartons |
| Unit Difference | Delivered − Accepted − Rejected; should be 0 |
| Rejected Value INR | Rejected units × PO unit cost |
| Open Units | Order units − accepted units for the PO line (never below 0) |
| PO Status | Not received, Partial, Complete or Over-received, judged on accepted units |

## Skills covered

`SUMIFS`, `SUM`, `COUNTIF`, `INDEX` / `MATCH`, `IFERROR`, `MAX`, nested `IF`, and review-status flags that catch unbalanced quantities, unknown or duplicate IDs and reason mismatches.

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Delivered units | 543 | Units at the dock |
| Accepted units | 537 | Stock to post |
| Rejected units | 6 | Hold for supplier follow-up |
| Rejection rate | 1.1% | Rejected units divided by delivered units |
| Rejected value INR | 1,77,229 | Rejected units at PO unit cost |
| Unbalanced documents | 0 | Quantity split needs correction |
| ID exceptions | 0 | Duplicate GRN ID or PO line not found |
| Reason exceptions | 0 | Reason does not match rejected units |
| Ordered units | 762 | All PO lines |
| Open units | 225 | Ordered less accepted |
| PO lines with open units | 22 | 11 not received and 11 partly received |

30 of the 52 PO lines are complete.

## Operating decision

Post accepted units only, then follow up on GRNs containing rejected units.

## Checks to reproduce

- Delivered units equal accepted plus rejected.
- Each GRN maps to a known PO line, and no GRN ID repeats.
- A GRN has a rejection reason only when it has rejected units.
- Rejected units are never included in accepted stock.
- Open units are based on accepted units, not delivered units.

## Data and refresh

All transaction, supplier, pricing and quantity records are synthetic. The `data/` folder contains CSV exports of the two input sheets. Formulas are bounded (GRN Log rows 2 to 48, PO Lines rows 2 to 53) so the workbook stays responsive. If you add GRNs, copy the Inward Check formulas down; if you add PO lines, copy the PO Status formulas down; then extend the ranges in MIS Report. Use Excel 365 to inspect and recalculate the file.

The supplied CSVs and saved report values were cross-checked for publication. Live recalculation in desktop Excel and compatibility with other spreadsheet apps were not independently tested.
