# Sales Performance MIS

Compare monthly category sales against target and separate margin pressure from volume shortfalls.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram. Period: January to March 2025. 620 sales lines across 8 categories (Smartphones, Laptops, Televisions, Refrigerators, Laundry, Air Conditioners, Audio, Small Appliances). 572 lines are completed and 48 are cancelled.

[Download the Excel workbook](./03_sales_performance_mis.xlsx) • [Interview guide](./INTERVIEW.md) • [LinkedIn draft](./LINKEDIN-DRAFT.md) • [Audit notes](./AUDIT.md)

![Report preview](./preview.png)

## How to use

1. Open the workbook in Excel 365 and start on **MIS Report** for the headline numbers and checks.
2. Go to **Category_Performance** to see actual vs target and gross margin for each month and category. Negative variances show in red.
3. To trace a number, find the line on **Sales_Build**, then the same Line ID on **Sales_Lines**.
4. To test a scenario, change a price, discount or status on Sales_Lines (on a copy) and watch the report update.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Headline metrics and checks |
| Category_Performance | 24 rows: actual, target, variance, attainment and gross margin for each month and category |
| Sales_Build | 620 calculated rows: net sales, COGS and gross profit per line |
| Sales_Lines | 620 synthetic source rows |
| Targets | 24 synthetic source rows, one per month and category |

## Data dictionary

| Column | Meaning |
|---|---|
| Order status | Only Completed lines count as sales; Cancelled lines are excluded |
| Net sales INR | Quantity × Unit price × (1 − Discount %), excluding GST, rounded to 2 decimals |
| COGS INR | Quantity × Unit cost |
| Gross profit INR | Net sales − COGS |
| Attainment % | Actual ÷ Target for the month and category |
| Gross margin % | Gross profit ÷ Net sales for the same month and category |

## Skills covered

`SUMIFS`, `SUM`, `COUNTIF`, `COUNTA`, `DATE` / `YEAR` / `MONTH`, `ROUND`, `IF` guards against dividing by zero, weighted margin calculation, and a tie-out check between the summary and the category table.

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Net sales INR | 3,06,68,943.76 | Completed sales after discount, excluding GST. |
| Gross profit INR | 69,48,850.76 | Net sales less cost of goods sold. |
| Gross margin % | 22.7% | Weighted gross margin. |
| Sales target INR | 2,99,27,000 | Sum of month/category targets. |
| Target attainment % | 102.5% | Total net sales divided by total target. |
| Sales versus target INR | 7,41,943.76 | A negative value indicates a shortfall. |
| Lines excluded | 48 | Cancelled lines, not counted in sales. |
| Category table tie-out | 0.00 | Net sales less the category table total. |

Overall sales are above target, but 9 of the 24 month and category combinations are below target. For the quarter, Televisions reached 96.0% and Air Conditioners 96.6%.

## Operating decision

Investigate categories below target and compare their gross margins before recommending more discounts.

## Checks to reproduce

- Sales less discounts and before GST are reported only for completed lines.
- Gross profit = net sales minus COGS; margin = total gross profit divided by total net sales.
- Monthly category amounts tie to the completed sales total (Category table tie-out = 0).
- Change one category name on Targets (on a copy): the tie-out should turn non-zero.

## Data and refresh

All line items, identifiers, amounts and names are synthetic. The `data/` folder contains CSV exports of the two input sheets. Formulas are bounded (Sales_Lines rows 2 to 621, Targets rows 2 to 25) so the workbook stays responsive. If you add lines, copy the Sales_Build formulas down and extend the ranges in MIS Report and Category_Performance. A new month or category needs its own row on Targets and Category_Performance; the tie-out turns non-zero until it is added. Use Excel 365 to inspect and recalculate the file.

The supplied CSVs and saved report values were cross-checked for publication. Live recalculation in desktop Excel and compatibility with other spreadsheet apps were not independently tested.
