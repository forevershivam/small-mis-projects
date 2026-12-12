# Daily Store Performance MIS

Tie store performance and daily cash close into one practical management report.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./10_daily_store_performance_mis.xlsx)

## How to use

Open in Excel 365 and start on **MIS Report**. Review target attainment, weighted conversion and the separate tender, cash and date exception counts. Trace a flagged **Daily_Check** date to **Daily_Input** and **Tender_Log**. Test a cash drop on a copy.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Daily_Check | 62 calculated rows |
| Daily_Input | 62 synthetic source rows |
| Tender_Log | 62 synthetic source rows |

## Data dictionary

| Sheet | Column | Meaning |
|---|---|---|
| Daily_Input | Gross Sales INR / Returns INR | Tax-inclusive billings and refunds used to calculate net sales. |
| Daily_Input | Footfall / Bills | Denominator and numerator of weighted conversion. |
| Tender_Log | Cash Sales INR / Card Sales INR / UPI Sales INR | Tenders to compare with same-day gross sales. |
| Tender_Log | Opening Float INR / Cash Refunds INR / Cash Drop INR | Drawer movements used to calculate expected closing cash. |
| Daily_Check | Tender Difference INR | Recorded tenders less gross sales. |
| Daily_Check | Cash Variance INR | Counted drawer cash less expected closing cash. |

## Skills covered

VLOOKUP, COUNTIF, IFERROR, IF, OR and weighted conversion.

## Sample results

Values below are saved in the workbook’s **MIS Report**.

| Metric | Result | Meaning |
|---|---:|---|
| Net sales (INR) | ₹86,43,148 | Gross sales less refunds; tax inclusive |
| Target attainment % | 85.3% | Share across the period |
| Weighted conversion % | 26.0% | Bills / visitors, not average daily rates |
| Tender exception days | 5 | Payments versus daily gross billings |
| Cash exception days | 6 | Drawer count versus expected cash |
| Date mapping exceptions | 0 | Daily source date missing or duplicated in tender log. |

## Operating decision

Investigate tender mismatches and cash variances separately, then discuss target misses with the store manager.

## Checks to reproduce

- Non-trading days do not count as missing target.
- Sales and tender reconciliation use the same GST-inclusive basis.
- Cash drops reduce expected closing drawer but do not reduce revenue.

## Workbook controls

Date-based tender lookups and date mapping controls.

## Data and refresh

The records are synthetic. The `data/` folder contains CSV exports of the input sheets. Filter or sort complete records, not individual columns. When adding rows, extend the affected input checks, calculation formulas and report ranges together. Live interaction in Excel Desktop was not independently tested.
