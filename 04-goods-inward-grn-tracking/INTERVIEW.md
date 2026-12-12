# Interview walkthrough

## 45-second answer

I built a fictional electronics store goods inward report to practise MIS reporting. It covers 47 goods receipt notes against 52 purchase order lines. Inward Check tests every GRN: delivered must equal accepted plus rejected, the PO line must exist, and a rejection reason must match the rejected units. The result is 543 units delivered, 537 accepted and 6 rejected, a 1.1% rejection rate worth ₹1.77 lakh. A second sheet compares each PO line's ordered units with accepted units, which shows 225 units still open across 22 PO lines.

## What to show

1. Start with the MIS Report and say what decision it supports: post accepted units only and chase suppliers on rejected and open units.
2. On Inward Check, filter REJECTED UNITS and show GRN006: 3 delivered, 2 accepted, 1 rejected for a damaged carton, worth ₹43,821.
3. On PO Status, show POL013: ordered 20, delivered 11, accepted 10, so 10 units are still open.
4. On a copy, change one accepted unit on GRN Log and show Unbalanced documents turn to 1.

## Formula walkthrough

- **Unit Difference:** `Delivered − Accepted − Rejected`. Anything other than 0 is flagged CHECK.
- **SKU and rejected value:** found from PO Lines with `INDEX` / `MATCH` on the PO Line ID; rejected value is rejected units × PO unit cost.
- **Review Status:** CHECK ID if the PO line is unknown or the GRN ID repeats, CHECK if units do not balance, CHECK REASON if the reason does not match the rejected units, REJECTED UNITS if there are rejects, else CLEAR.
- **PO Status:** `SUMIFS` of delivered, accepted and rejected units from GRN Log for each PO line; Open Units = `MAX(Order − Accepted, 0)`.

## Interview question: a shipment can arrive in full but still leave an open stock shortfall

Delivered units count what reached the dock, but only accepted units can be posted to stock. If 14 units are ordered and 14 arrive but 1 is damaged, 13 are accepted and 1 unit is still open, so the PO line is only partly complete. That is why PO Status judges lines on accepted units, not delivered units.

In this data, POL007 shows the opposite pattern: 14 ordered, 15 delivered (3 then 12), 1 rejected, 14 accepted. The supplier sent one extra unit to replace the damaged one, so the line is complete. POL019 and POL031 behave the same way. I tested the shortfall case on a copy by reducing the second POL007 shipment by one unit: delivered became 14 (in full), accepted 13, and the line moved to Partial with 1 open unit.

## Likely questions

**What is a GRN?** A goods receipt note: the record of what arrived at the dock against a PO line, with accepted and rejected quantities.

**Why post accepted units only?** Rejected stock is damaged or disputed and goes back to the supplier. Posting it would overstate inventory.

**Why can a PO line have more than one GRN?** Suppliers deliver in parts. Six PO lines here have two GRNs each, usually a short first delivery followed by the rest.

**What would you add next?** Delivery lateness against the promised date and supplier-wise rejection rates.

**What are the limits?** One store, synthetic data, no lateness measure, and formulas bounded to 47 GRNs and 52 PO lines.

## Validation checks

- Delivered units equal accepted plus rejected.
- Each GRN maps to a known PO line and no GRN ID repeats.
- Rejection reason matches rejected units.
- Open units use accepted units, not delivered units.

## Resume line after reviewing and testing the workbook

Developed an Excel MIS workbook for a simulated electronics retailer, testing formula-based reports against source records and documenting exception-handling rules.
