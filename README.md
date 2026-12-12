# Small MIS Projects

Ten Excel case studies for everyday retail operations: stock, payroll, sales, purchase orders, returns and daily store close. Each folder includes one Excel workbook, two synthetic CSV inputs and a short walkthrough. The portfolio contains **3,820 input rows across 20 CSVs** (headers excluded). These are practice scenarios, not real operating results.

## Project index

| Project | Focus | Synthetic inputs | Excel formulas in use |
|---|---|---|---|
| [01. Inventory Management MIS](./01-inventory-management-mis/) | Closing stock, reorder decisions and stock reconciliation | 48 SKUs · 295 stock movements | `SUMIFS` totals receipts, returns, sales and write-offs by SKU; `INDEX` + `MATCH` + `SMALL` build the prioritized exception queue; `COUNTIF` counts stock alerts. |
| [02. Employee Payroll MIS](./02-employee-payroll-mis/) | Attendance, overtime, net pay, and payroll controls | 48 employee records · 48 attendance records | `INDEX` + `MATCH` look up staff and attendance by employee ID; `SUMIFS` totals attendance and pay inputs; `ROUND` rounds prorated pay. |
| [03. Sales Performance MIS](./03-sales-performance-mis/) | Sales targets, weighted margin, and category performance | 620 sales lines · 24 category/month targets | `DATE`, `YEAR` and `MONTH` assign a month to each line; `IF` excludes non-completed sales; `SUMIFS` rolls up sales and margin by category and month. |
| [04. Goods Inward & GRN Tracking](./04-goods-inward-grn-tracking/) | Purchase order receipts, rejected units, and open quantities | 52 PO lines · 47 goods-receipt records | `INDEX` + `MATCH` retrieve details from the purchase-order line; `SUMIFS` aggregates received, accepted and rejected quantities by line. |
| [05. Physical Stock Reconciliation](./05-physical-stock-reconciliation/) | Book stock, count coverage, and variance exceptions | 64 book-stock rows · 60 count records | `COUNTIF` / `COUNTIFS` check for one valid count; `SUMIF` fetches the recount when available, otherwise the original count; `ABS` shows the magnitude of the value variance. |
| [06. Purchase Order Tracking](./06-purchase-order-tracking/) | Ordered, received, pending and overdue quantities | 52 purchase orders · 47 receipts | Exact-match `VLOOKUP` checks the receipt date against the PO date; `SUMIFS` totals valid accepted units by the report cut-off; `MAX` keeps pending quantity nonnegative. |
| [07. Customer Returns MIS](./07-customer-returns-mis/) | Invoice matching, return eligibility and exceptions | 160 sales rows · 42 returns | Exact-match `VLOOKUP` retrieves sale details for each return; `SUMIFS` checks cumulative return quantities against units sold. |
| [08. Stock Replenishment MIS](./08-stock-replenishment-mis/) | Demand, lead times, stock and pack-rounded reorder decisions | 64 SKU policy rows · 1,792 daily demand rows | `SUMIF` totals demand by SKU for the 28-day average; `ROUNDUP` rounds reorder thresholds and order quantities to whole units or pack multiples. |
| [09. Supplier Performance MIS](./09-supplier-performance-mis/) | Supplier delivery, completeness and receipt quality | 120 PO lines · 113 receipts | `SUMIFS` totals eligible receipts by deadline and as-of date; `COUNTIFS` counts passed and failed lines for each supplier's on-time, in-full rate. |
| [10. Daily Store Performance MIS](./10-daily-store-performance-mis/) | Sales, conversion, tender and cash reconciliation | 62 daily input rows · 62 tender records | Exact-match `VLOOKUP` retrieves tender values by date; `COUNTIF` flags missing or duplicate dates; `IFERROR` handles undefined conversion and average-sale ratios. |

## Workbook examples

**Inventory report.** This supplied Project 01 snapshot shows the report’s closing units, reorder queue counts and stock tie-out. The values match the current workbook’s saved report values.

![Inventory MIS Report showing stock totals and exception counts](./docs/inventory-mis-report.png)

**Underlying stock movements.** This crop-style render shows the header and first six rows of `Movements!A1:E7` from the same workbook. The only identifiers shown are fictional movement and SKU codes; no names or contact details appear.

![Six synthetic Movements sheet rows showing transaction ID, date, SKU, movement type and units](./docs/inventory-movements-sample.png)

## Using the workbooks

Start with a project’s README to find the input sheets, report and checks. Open the workbook in desktop Excel and use the supplied CSVs as reference inputs. If you add rows, check the formula ranges before relying on the new totals. The formula examples above were verified against the published workbooks; this does not claim recalculation was tested in every spreadsheet app.
