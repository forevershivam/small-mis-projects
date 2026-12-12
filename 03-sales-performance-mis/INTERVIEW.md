# Interview walkthrough

## 45-second answer

I built a fictional electronics store sales report to practise MIS reporting. It covers 620 sales lines over January to March. Only completed lines count, so 48 cancelled lines are excluded. Sales_Build works out net sales, cost and gross profit per line, and the Category_Performance sheet compares actual sales with the target for each month and category. Overall net sales are ₹3.07 crore against a ₹2.99 crore target, which is 102.5%, but 9 of the 24 month and category combinations are below target. I read attainment and gross margin side by side before suggesting any discounts.

## What to show

1. Start with the MIS Report and say what decision it supports: which categories to investigate before discounting.
2. Open Category_Performance and point out a below-target row.
3. Trace one line: SL-0021 is 1 laptop at ₹39,399 with 0% discount and cost ₹28,621, so gross profit is ₹10,778.
4. On a copy, change one line's status to Cancelled and show net sales and attainment drop.

## Formula walkthrough

- **Sold units:** the quantity if the status is Completed, otherwise 0, so cancelled lines add nothing.
- **Net sales:** `ROUND(units × unit price × (1 − discount), 2)`.
- **Gross profit:** net sales − (units × unit cost).
- **Category_Performance actual:** `SUMIFS` of net sales for that month and category.
- **Gross margin %:** gross profit for that month and category ÷ its net sales.
- **Category table tie-out:** total net sales minus the table total; non-zero means a month or category has no target row.

## Interview question: why not add up line margin percentages, and why are targets at month and category level?

Margin percentages cannot be added or averaged simply, because a large sale and a small sale would count equally. Here the simple average of the 572 line margins is 21.8%, but the correct weighted margin (total gross profit ÷ total net sales) is 22.7%. Targets are set at month and category level because that is how a store plans and stocks, so comparing a category's actual with its own target is fair, while one overall target would hide which category is behind.

## Reading margin and volume together

- **March Laundry:** 88.2% of target, but gross margin 27.2%, above the overall 22.7%. Margin is healthy, so the gap looks like a volume shortfall, and discounting would give margin away.
- **January Audio:** 92.3% of target and gross margin 17.2%, below the overall 22.7%. Audio margins stay between 16% and 17% in all three months, so more discounts would make an already thin margin thinner.

## Likely questions

**Why exclude cancelled lines?** They are not revenue. Including them would overstate sales by about ₹29 lakh at list price.

**Why is the report excluding GST?** GST is collected for the government and is not the store's sales or margin.

**What would you add next?** A column that labels each below-target row as a volume or margin issue, and units sold and average discount per category.

**What are the limits?** One store, one quarter, synthetic data, and formulas bounded to 620 lines and 24 targets.

## Validation checks

- Only completed lines are counted in sales.
- Gross profit = net sales − COGS; margin = total gross profit ÷ total net sales.
- Category table tie-out = 0.

## Resume line after reviewing and testing the workbook

Developed an Excel MIS workbook for a simulated electronics retailer, testing formula-based reports against source records and documenting exception-handling rules.
