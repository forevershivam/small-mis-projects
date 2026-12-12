# Inventory Management MIS

Track closing stock and identify items that need replenishment for a single Gurugram electronics store.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram. Movement period: 1 to 28 January 2025. 48 SKUs across 6 categories (Smartphones, Laptops, Televisions, Refrigerators, Laundry, Air Conditioners).

[Download the Excel workbook](./01_inventory_management_mis.xlsx) • [Interview guide](./INTERVIEW.md) • [LinkedIn draft](./LINKEDIN-DRAFT.md) • [Audit notes](./AUDIT.md)

![Report preview](./preview.png)

## How to use

1. Open the workbook in Excel 365 and start on **MIS Report** for the headline numbers.
2. Go to **Exception_Queue** to see every SKU that needs action, most urgent first.
3. To trace any number, open **Stock_Build**, find the SKU row, then filter **Movements** by that SKU.
4. To test a scenario, change a value in **SKU_Input** or **Movements** (on a copy) and watch the report update.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision, headline metrics and data checks |
| Exception_Queue | SKUs needing action (negative, out of stock, reorder), sorted by urgency |
| Stock_Build | 48 calculated rows: one per SKU, movement totals and closing status |
| SKU_Input | 48 synthetic source rows |
| Movements | 295 synthetic source rows |

## Data dictionary

| Sheet | Column | Meaning |
|---|---|---|
| SKU_Input | Opening units | Stock on hand at the start of the period |
| SKU_Input | Reorder point | If closing units are at or below this, the SKU needs replenishment |
| SKU_Input | Unit cost INR | Cost used to value closing stock |
| Movements | Movement type | Receipt and Customer return add stock; Sale and Write-off reduce it |
| Stock_Build | Closing units | Opening + Receipts + Sellable returns − Sales − Write-offs |
| Stock_Build | Stock status | Check negative, Out of stock, Reorder or OK |

## Skills covered

`SUMIFS`, `COUNTIF`, `SUMPRODUCT`, `INDEX`, `SMALL`, `MOD`, nested `IF`, conditional formatting, freeze panes, separate input / calculation / report sheets, and reconciliation checks.

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Closing units | 2,111 | Sellable closing stock after all movements. |
| Closing value INR | 6,05,35,917 | Closing stock at SKU unit cost. |
| Out-of-stock SKUs | 6 | Zero sellable units. |
| Reorder SKUs | 3 | Positive units at or below reorder point. |
| Negative-stock SKUs | 0 | Investigate before treating the ledger as final. |
| Ledger tie-out | 0 | Raw Movements vs closing units. Should equal zero. |
| Unmapped movement rows | 0 | Rows with an unknown SKU or movement type. Should equal zero. |
| Exception SKUs | 9 | Out of stock + Reorder + Negative. |

## Operating decision

Filter out-of-stock first, then review items at or below reorder point. Validate movements before raising a purchase request.

## Checks to reproduce

- Opening units + receipts + sellable returns − sales − write-offs = closing units.
- A sellable return increases on-hand units; a write-off reduces them.
- At the reorder point an item must show Reorder; zero units must show Out of stock.
- Change one movement type to a misspelling: Ledger tie-out and Unmapped movement rows should turn non-zero.

## Data and refresh

All transaction, stock and pricing records are synthetic. The `data/` folder contains CSV exports of the two input sheets. Formulas are bounded (Movements rows 2 to 296, SKU rows 2 to 49) so the workbook stays responsive. If you add rows, copy the Stock_Build formulas down and extend the ranges in MIS Report and Exception_Queue. Use desktop Excel 365 to inspect and recalculate the file. The sample results were cross-checked against the CSVs and saved workbook values; interactive Excel recalculation and compatibility with Excel for the web or other spreadsheet apps were not tested.
