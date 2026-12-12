# Verification notes

- Both Excel input sheets match the supplied CSV exports: 48 SKUs and 295 movements.
- Independent reconciliation gives 2,111 closing units worth INR 60,535,917 at unit cost. Six SKUs are out of stock, three are at or below the reorder point with positive stock, and none have negative stock.
- The saved report shows a zero ledger tie-out, zero unmapped movements and nine exceptions. The saved exception queue contains nine matching rows.
- The workbook archive passed its integrity check. No macros, external workbook links or embedded files were found; no saved formula errors were found.
- These checks cover source data and saved values. Excel 365 recalculation and interactive behavior were not tested in desktop Excel. See the README for manual checks.
