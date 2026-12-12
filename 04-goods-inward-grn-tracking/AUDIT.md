# Audit and change log: Project 04

Audited 12 December 2026. Delivered, accepted and rejected units and the rejection rate were recalculated independently from the CSV files and matched the workbook exactly (543, 537, 6, 1.1%).

## Issues found and fixed

| # | Issue | Fix |
|---|---|---|
| 1 | Inward Check had GRN ID, PO Line ID and Receipt Date typed in separately and took the quantities from GRN Log by row position. Sorting GRN Log would have mixed up IDs and units without any error. | Every Inward Check column now comes from GRN Log directly. |
| 2 | The README said each GRN maps to a known PO line, but an unknown PO line only showed #N/A in the SKU column and the MIS Report did not flag it. | Added the review status CHECK ID (unknown PO line or duplicate GRN ID) and an **ID exceptions** metric. Tested. |
| 3 | Rejection Reason sat in GRN Log but was not shown or checked, although the next action is to follow up on rejected units. | Added Rejection Reason to Inward Check, plus CHECK REASON and a **Reason exceptions** metric. Tested. |
| 4 | Unit cost was never used, so the rejected stock had no value. | Added **Rejected Value INR** (₹1,77,229). |
| 5 | The report stopped at GRN level, so the interview point about an open shortfall was not visible in the workbook. | Added a **PO Status** sheet and the metrics Ordered units, Open units and PO lines with open units (762, 225, 22). Tested a full arrival with one rejected unit: the line became Partial with 1 open unit. |
| 6 | MIS Report showed "543." and "0." (extra dot from the number format). | Number format changed to `#,##0`. |
| 7 | Stray "x" in cell A2, banner rows and an empty column A on every sheet. | Removed. Every table starts at A1 with its header in row 1. |
| 8 | README data note was copied from other projects and mentioned stock and staffing. LinkedIn takeaway was only the interview question. | Both rewritten for this project. |

Tests run on copies: a changed accepted quantity (Unbalanced 1), an unknown PO line plus a duplicate GRN ID (ID exceptions 3), a rejected GRN with reason None (Reason exceptions 1), and a full arrival with one rejected unit (Open units 226, PO lines with open units 23).

## Known limits (documented, not changed)

- The full-arrival shortfall in the interview question does not occur in this data. The three lines that received an extra unit (POL007, POL019, POL031) were replaced by the supplier. The workbook handles the case, as tested.
- Lateness against the promised date is not measured here.
- One store, synthetic data. Formulas stop at GRN Log row 48 and PO Lines row 53.
- A row shows only its first issue (ID, then units, then reason) even if it has more than one.

## Files in this folder

`04_goods_inward_grn_tracking.xlsx`, `README.md`, `INTERVIEW.md`, `LINKEDIN-DRAFT.md`, `portfolio.json`, `preview.png`, `AUDIT.md`, `data/po_lines.csv`, `data/grn_log.csv`

## Publication cross-check

The 52 purchase order rows and 47 receipt rows match the workbook. Independent totals are 543 delivered, 537 accepted, 6 rejected and 225 units still open. The supplied workbook and CSV bytes are unchanged. No saved cell errors were found; this check did not recalculate the workbook in desktop Excel.
