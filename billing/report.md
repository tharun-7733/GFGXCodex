# Billing shows the remaining balance as the invoice total

**Page** — HMS Medico · Student Lab · Billing  
https://hms-medico-77w5.vercel.app/#billing

## Steps to reproduce

1. Open Billing, leave Patient blank and select **partial** under Status. Click Apply filters and wait for the table to load.
2. Find a row showing ₹60.00 in both Total and Balance. Click View on that row. Compare the three fields labelled total Amount, amount Paid and balance with the table.
3. Close the details and repeat with a row showing ₹50.00 in both columns.
4. Change Status to **paid**, apply the filter and open a row showing ₹0.00 in both columns.

## Expected result

Total should match the invoice amount after tax and discounts. Balance should show what remains after payments. Paying a bill in full should leave the original charge visible alongside a zero balance.

## Actual result

The first invoice showed ₹100 total, ₹40 paid and ₹60 remaining in View. The table displayed ₹60 in both columns. A second invoice showed ₹90 total and ₹40 paid, but both columns displayed ₹50. A fully paid ₹100 invoice appeared as ₹0 total and ₹0 balance.

I reopened the first invoice and reproduced the discrepancy. Someone reconciling charges from the list could mistake a settled invoice for a free service. The detail view still showed the original amount. I made no payments or changes.
