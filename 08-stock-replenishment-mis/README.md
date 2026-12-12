# Stock Replenishment MIS

Convert 28 days of demand, inventory position and lead times into pack-rounded buy suggestions.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./08_stock_replenishment_mis.xlsx)

## How to use

Open in Excel 365 and start on **MIS Report**. Check the proposed units, budget and mapping exceptions in **MIS Report**. Filter `Buy` or `No Demand` in **Buy_Plan**. Trace an SKU to **SKU_Policy** and **Demand_28D**. Test lead time or pack size on a copy.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Buy_Plan | 64 calculated rows |
| SKU_Policy | 64 synthetic source rows |
| Demand_28D | 1,792 synthetic source rows |

## Data dictionary

| Sheet | Column | Meaning |
|---|---|---|
| Demand_28D | Units Sold | Units for that SKU and date; zero days remain in the 28-day window. |
| SKU_Policy | On Hand / Reserved / Valid Inbound | Supply, committed units and inbound stock eligible to count. |
| SKU_Policy | Lead Days / Review Days / Pack Qty | Days to delivery, time between reviews and minimum pack multiple. |
| Buy_Plan | Daily Demand / Stock Position | 28-day units divided by 28; on hand plus inbound minus reserved. |
| Buy_Plan | Reorder Point / Order-up-to | Lead-time demand plus safety stock; order-up-to also covers review days. |
| Buy_Plan | Suggested Buy Qty / Buy Cost INR | Pack-rounded purchase and cost before tax and freight. |

## Skills covered

SUMIF, COUNTIF, ROUNDUP, MAX, IF, AND and pack rounding.

## Sample results

Values below are saved in the workbook’s **MIS Report**.

| Metric | Result | Meaning |
|---|---:|---|
| SKUs to buy | 11 | Triggered after inbound and reservations |
| Suggested units | 435 | Pack-rounded buy quantity |
| Budget estimate (INR) | ₹1,03,15,120 | Before tax and freight |
| Zero-demand SKUs | 4 | Examine ranging before adding inventory |
| Demand mapping exceptions | 0 | Demand records without exactly one policy SKU. |

## Operating decision

Review replenishment spend alongside slow/no-demand SKUs before placing orders.

## Checks to reproduce

- Demand horizon includes zero-demand days.
- Only valid inbound is included in the source.
- Suggested buy quantities respect pack multiples.

## Workbook controls

Demand-to-SKU mapping checks and existing 28-day pack rounding model.

## Data and refresh

The records are synthetic. The `data/` folder contains CSV exports of the input sheets. Filter or sort complete records, not individual columns. When adding rows, extend the affected input checks, calculation formulas and report ranges together. Live interaction in Excel Desktop was not independently tested.
