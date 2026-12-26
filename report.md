# Pharmacy ignores medication search in Low stock

**Page** — HMS Medico · Student Lab · Pharmacy  
https://hms-medico-77w5.vercel.app/#pharmacy

## Steps to reproduce

1. Open Pharmacy and wait for the inventory table to load. Leave Category blank and keep Inventory view set to All medications.
2. Enter **Paracetamol** in Search medications. Click Apply filters and check the medication names and record count.
3. Keep the search text in place. Change only Inventory view to **Low stock**, click Apply filters again and wait for the table to finish loading.
4. Check the first two medication names and the total below the table. Then erase only the search text, keep Low stock selected and click Apply filters again.

## Expected result

Selecting Low stock should narrow the nine Paracetamol matches to those that meet the low stock criteria. Clearing the search should then reveal the other medications that need restocking.

## Actual result

All medications returned nine records, each containing Paracetamol. Switching to Low stock increased the count to **490 records** even though Paracetamol remained visible in the search box. The first two entries were HPQA1223aEdit and RPZ-Neg Drug. Only four rows contained Paracetamol. Clearing the search returned the same total and the same first two entries.

I repeated the search after reloading Pharmacy and saw the same increase from nine to 490. Staff checking whether a specific medication needs reordering must scan hundreds of unrelated entries.
