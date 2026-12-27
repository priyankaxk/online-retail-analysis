# First look at the online retail data

I started with a question that seemed simple. If a customer shows up twice, did they actually buy twice?

## What counts as an order?

At first I thought repeated invoice numbers were duplicates. Then I realised that one invoice can have several products on it. Each row represents one line on the invoice. If I removed rows just because the invoice number repeated, I'd lose part of the order.

I built an Excel PivotTable with `CustomerID`, `InvoiceDate` and `InvoiceNo` in Rows. That let me follow one customer's purchases across different dates.

| Customer | What I saw in the PivotTable |
| --- | --- |
| 12346 | Invoice 541431 at 10:01 on 18 January 2011, followed by C541433 at 10:17 that day |
| 12347 | Seven purchase invoices on seven different dates |
| 12348 | Four purchase invoices on four different dates |

The first customer is why I checked the invoice numbers. UCI marks cancellations with a **C** prefix, so the second entry doesn't count as another purchase. The 16-minute gap caught my eye. I'd still need to compare the products and quantities to see whether the cancellation matches the earlier sale.

Customer 12347 bought more often than 12348. I’ll need to compare their net spending before I can say who spent more.

## What I’m keeping an eye on

- **Negative quantities.** I found some even on rows where the unit price was zero. I'll keep them while I check the invoice prefix and price. Removing a genuine reversal would overstate net sales. A zero-price line changes the unit count but adds £0 to sales.
- **Missing customer IDs.** I'll keep valid sales in revenue totals. I can show “Unknown” in a report, but I'll leave those rows out of unique customer and repeat purchase counts. Otherwise I could end up creating one very loyal customer who doesn't exist.
- **Blank descriptions.** Some zero-price rows were missing both the description and the customer ID. I'll check whether the same stock codes have descriptions elsewhere.

## Next check

In Power Query, I'll count how many negative-quantity rows have a C-prefixed invoice and how many don't. Then I'll look at a few examples from each group before deciding how to classify them.

[Dataset and field definitions — Daqing Chen, Online Retail (2015), UCI Machine Learning Repository](https://doi.org/10.24432/C5BW33) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
