# Customer Returns MIS

Triage return requests using invoice evidence and a synthetic seven-day store policy.

**Scenario:** Nexora Electronics, a fictional single-store retailer in Gurugram.

[Download the Excel workbook](./07_customer_returns_mis.xlsx)

## Workbook map

| Tab | Purpose |
|---|---|
| MIS Report | Decision and headline metrics |
| Return_Check | 42 calculated rows |
| Sales | 160 synthetic source rows |
| Return_Log | 42 synthetic source rows |

## Sample results

| Metric | Result | Meaning |
|---|---:|---|
| Return requests | 42 | All requests in the log |
| Eligible refund exposure (INR) | 6,32,779 | Estimated amount; not cash already paid |
| Unmatched requests | 2 | Needs supporting sales evidence |
| Quantity review | 2 | Current or cumulative request exceeds quantity |
| Date review | 17 | Outside fictional seven-day policy |

## Operating decision

Prioritise unmatched receipts and excess quantities; review out-of-window claims before issuing refunds.

## Checks to reproduce

- Check missing invoice lines are held.
- Check requests cannot exceed originally sold units.
- Compare refunds with eligible quantities × selling price.

## Data and refresh

All transaction, stock, supplier, pricing and staffing records are synthetic. Where a person name appears, it is an independently shuffled combination, assigned to a fictional ID. No source identity lists or original transactions are bundled. The data folder contains CSV exports of the synthetic inputs. The spreadsheet uses bounded Excel formulas so it stays responsive. Edit the source input cells to test the scenario. Fixed-size ranges are intentional; when adding records, extend all source checks, build formulas and report ranges together. Sort/filter source records as complete rows, not individual columns. Use Excel 365 to inspect and recalculate the file.

## Upgraded controls

- Sales checks unique invoice-line IDs, valid sales dates, positive integer quantities and non-negative unit price.
- Return_Log checks unique return IDs, valid dates and positive integer requested units. Duplicate requests are held before refund; unknown sales lines are classified as unmatched.
- Return_Check calculates cumulative requests by invoice line and return date, not row position. Requests on the same day are grouped conservatively: if the cumulative request exceeds sold quantity, that day's requests are held. Earlier valid logged requests count toward the review even when outside the date policy; this is a triage model, not a posted refund ledger.
- The fictional seven-day window is an editable report parameter. Requests before the sale date or outside the policy are reviewed. Refund exposure is only calculated for eligible rows.
- MIS Report adds eligibility, source exceptions, decision-count and refund-value tie-outs.

## Verification

Independent CSV calculation: 42 requests, 21 eligible, 2 unmatched, 2 quantity review, 17 date review and ₹632,779 estimated eligible refund exposure. Tested duplicate return IDs (both held) and reversed source order (same refund exposure and zero status tie-out). Original inputs restored after testing.

**Excel skills:** SUMIFS, COUNTIFS, VLOOKUP, IFERROR, IF, SUMPRODUCT and date/quantity policy checks.

## How to use

Open in Excel 365 Desktop, start at MIS Report, then inspect the calculated and source sheets. Source CSV files are unchanged. Formula-engine testing and independent CSV checks were completed; Excel Desktop was not available for interactive testing. The existing four-sheet structure is preserved.
