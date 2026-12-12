# LinkedIn draft

I'm working on practical Excel MIS projects for electronics retail. This one is **Goods Inward & GRN Tracking**.

It checks dock receipts for a fictional Gurugram electronics store: 47 goods receipt notes against 52 purchase order lines. 543 units were delivered, 537 accepted and 6 rejected for damaged cartons (1.1%, worth about ₹1.77 lakh). Comparing ordered with accepted units also showed 225 units still open across 22 PO lines.

This is a practice project with synthetic data. I kept the source sheets separate from the calculations and added checks for unbalanced quantities, unknown PO lines, duplicate GRN IDs and missing rejection reasons.

What I learned: a shipment that arrives in full can still leave a shortfall, because only accepted units count towards the order.

Workbook and notes: https://github.com/forevershivam/small-mis-projects/tree/main/04-goods-inward-grn-tracking

#Excel #MISReporting #RetailAnalytics
