# Interview walkthrough

I built this inventory report around one question: which products need attention before the next purchasing cycle? I used the movement ledger to calculate stock on hand for 48 products, then built an exception queue so a store operator doesn't have to scan every row. The sample report flags six out-of-stock SKUs and three more at or below their reorder points.

## What to show

1. Start on **MIS Report**. Explain why you check the ledger tie-out before acting on the report.
2. Open **Exception_Queue**. Pick NX-103: seven units remain against a reorder point of fourteen.
3. Trace that SKU in **Stock_Build** and **Movements**. Explain why sellable returns add units and write-offs remove them.
4. On a copy in Excel 365, change one movement and confirm that the report and queue update as expected.
