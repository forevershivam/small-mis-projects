# Customer Returns MIS

Triage return requests using invoice evidence and a synthetic seven-day store policy.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./07_customer_returns_mis.xlsx)

## How to use

Open in Excel 365 and start on **MIS Report**. Review the policy, refund exposure and exceptions in **MIS Report**. Filter decisions in **Return_Check** and trace each case by Sales Line ID to **Sales** and **Return_Log**. Test policy changes on a copy.

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Return_Check | 42 calculated rows |
| Sales | 160 synthetic source rows |
| Return_Log | 42 synthetic source rows |

## Data dictionary

| Sheet | Column | Meaning |
|---|---|---|
| Sales | Sales Line ID / Sale Date | Receipt-line key and purchase date. |
| Sales | Quantity Sold / Unit Sale INR | Sold units and selling price used for the refund estimate. |
| Return_Log | Return ID / Requested Qty | Unique request key and units being returned. |
| Return_Check | Cumulative requests | Total units requested against the same line on or before the return date. |
| Return_Check | Eligible Refund INR | Eligible quantity times sale price; not a payment record. |

## Skills covered

SUMIFS, COUNTIFS, VLOOKUP, IFERROR, IF, SUMPRODUCT and date/quantity policy checks.

## Sample results

Values below are saved in the workbook’s **MIS Report**.

| Metric | Result | Meaning |
|---|---:|---|
| Return requests | 42 | All requests in the log |
| Eligible refund exposure (INR) | ₹6,32,779 | Estimated amount; not cash already paid |
| Unmatched requests | 2 | Needs supporting sales evidence |
| Quantity review | 2 | Current or cumulative request exceeds quantity |
| Date review | 17 | Outside fictional seven-day policy |
| Return input exceptions | 0 | Duplicate ID, invalid date or requested units. |
| Policy window (days) | 7 | Fictional store policy; adjust only for scenario testing. |
| Sales input exceptions | 0 | Duplicate sales line, invalid date, quantity or price. |
| Input review requests | 0 | Hold until source data is corrected. |
| Eligible requests | 21 | Requests passing source, quantity and date checks. |
| Request status tie-out | 0 | Must be zero: all requests assigned to one decision. |
| Refund tie-out INR | ₹0 | Must be zero: eligible units multiplied by sale price. |

## Operating decision

Prioritise unmatched receipts and excess quantities; review out-of-window claims before issuing refunds.

## Checks to reproduce

- Check missing invoice lines are held.
- Check requests cannot exceed originally sold units.
- Compare refunds with eligible quantities × selling price.

## Workbook controls

- Sales checks unique invoice-line IDs, valid sales dates, positive integer quantities and non-negative unit price.
- Return_Log checks unique return IDs, valid dates and positive integer requested units. Duplicate requests are held before refund; unknown sales lines are classified as unmatched.
- Return_Check calculates cumulative requests by invoice line and return date, not row position. Requests on the same day are grouped conservatively: if the cumulative request exceeds sold quantity, that day's requests are held. Earlier valid logged requests count toward the review even when outside the date policy; this is a triage model, not a posted refund ledger.
- The fictional seven-day window is an editable report parameter. Requests before the sale date or outside the policy are reviewed. Refund exposure is only calculated for eligible rows.
- MIS Report adds eligibility, source exceptions, decision-count and refund-value tie-outs.

## Verification

Independent CSV calculation: 42 requests, 21 eligible, 2 unmatched, 2 quantity review, 17 date review and ₹6,32,779 estimated eligible refund exposure. Tested duplicate return IDs (both held) and reversed source order (same refund exposure and zero status tie-out). Baseline inputs restored after testing.

## Data and refresh

The records are synthetic. The `data/` folder contains CSV exports of the input sheets. Filter or sort complete records, not individual columns. When adding rows, extend the affected input checks, calculation formulas and report ranges together. Live interaction in Excel Desktop was not independently tested.
