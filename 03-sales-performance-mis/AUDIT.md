# Audit and change log: Project 03

Audited 12 December 2026. Net sales, gross profit, margin and target totals were recalculated independently from the CSV files and matched the workbook exactly (net sales ₹3,06,68,943.76, gross profit ₹69,48,850.76, margin 22.66%).

## Issues found and fixed

| # | Issue | Fix |
|---|---|---|
| 1 | The MIS Report held two tables stacked on one sheet, so column widths clashed (for example Actual INR sat in a 57-wide column). | The 24-row month and category table moved to its own **Category_Performance** sheet. MIS Report now holds only the summary. |
| 2 | The README promised that monthly category amounts tie to total sales, but nothing checked it. A line with no matching target row would be left out of the table silently. | Added **Category table tie-out**. Tested: renaming one category on Targets gave a tie-out of ₹14,81,374.60. |
| 3 | No visibility of lines left out of sales. | Added **Lines excluded** (48 cancelled lines). Tested: changing a status made it 49. |
| 4 | The interview question about margin percentages had no worked example. | INTERVIEW now shows the simple average (21.8%) against the weighted margin (22.7%). |
| 5 | Stray "x" in cell A2, banner rows and an empty column A on every sheet. | Removed. Every table starts at A1 with its header in row 1. |
| 6 | The README data note said quantities and discounts were informed by aggregate quartiles of supplied orders, which readers cannot verify and may find confusing. | Replaced with a plain statement that all records are synthetic. Restore it if you want that provenance stated. |
| 7 | LinkedIn draft takeaway read "Check whether summing line margin percentages...". | Rewritten with the actual results. |

## Known limits (documented, not changed)

- The workbook shows attainment and gross margin side by side but does not label a row as a volume or a margin issue, and the report does not show units or discount levels.
- One store, one quarter, synthetic data. Prices are treated as excluding GST.
- Formulas stop at Sales_Lines row 621 and Targets row 25. A new month or category needs its own target row.
- Sales associate names come from the same fictional name pool as Project 02, but 12 of the 16 associates are listed there under Receiving, Cash Desk or Service. The two projects are not linked, so no number is affected.

## Files in this folder

`03_sales_performance_mis.xlsx`, `README.md`, `INTERVIEW.md`, `LINKEDIN-DRAFT.md`, `portfolio.json`, `preview.png`, `AUDIT.md`, `data/sales_lines.csv`, `data/targets.csv`

## Publication cross-check

The 620 sales rows and 24 target rows match the workbook. Independent totals are INR 30,668,943.76 net sales, INR 6,948,850.76 gross profit, and INR 29,927,000 target. The supplied workbook and CSV bytes are unchanged. No saved cell errors were found; this check did not recalculate the workbook in desktop Excel.
