# HMS Medico verification notes

Use the [Student Lab](https://hms-medico-77w5.vercel.app/). I verified these behaviors through the interface on 26 December 2026. No changes to shared records were required. Counts, dates and row positions may change. The priorities below reflect likely workflow impact. No financial loss, clinical harm, data corruption or outage was established.

## Strongest evidence

### 1. Billing duplicates the balance in Total

In [Billing](https://hms-medico-77w5.vercel.app/#billing), select partial, apply and compare View against the same row. Repeat for paid. These are three examples of one issue.

| Status | Detail total | Paid | Balance | List total |
|---|---:|---:|---:|---:|
| Partial | ₹100 | ₹40 | ₹60 | ₹60 |
| Partial | ₹90 | ₹40 | ₹50 | ₹50 |
| Paid | ₹100 | ₹100 | ₹0 | ₹0 |

The second detail showed a ₹100 subtotal, ₹10 tax and ₹20 discount. That gives ₹90 before payments. A list-based reconciliation would understate charges. Reopening the first detail confirmed the mismatch. The underlying stored amount was not independently assessed.

### 2. Care team Department misses exact matches

Open [Care team](https://hms-medico-77w5.vercel.app/#doctors). Clear filters, enter Cardiology only in Department and apply. All four results had Cardiology under Specialization. Only one had Cardiology under Department. Two showed AA-AG-Cardio and one was blank.

Clear, enter AA-AG-Cardio in Department and apply. The two visible department matches disappeared and the count was zero. Both searches reproduced. Searching Cardiology in Specialization provided a control with the same four results. A user could conclude that a staffed department has no members.

### 3. Low stock loses the medication search

In [Pharmacy](https://hms-medico-77w5.vercel.app/#pharmacy), search Paracetamol with All medications and apply. All nine results matched. Change only Inventory view to Low stock and apply. The search remained visible, but only four of 490 rows included Paracetamol. Removing the search term produced 490 again. Repeating after reload confirmed the increase. The result should be the intersection of the two filters.

## Dashboard and queue checks

Wait for all [Overview](https://hms-medico-77w5.vercel.app/#overview) sections before selecting a link. Tests 5–7 concern separate queues with similar navigation behavior. A reviewer may group them together if View all is designed to open the full module.

### 4. Upcoming appointments shows dates in the past

Read the Visit column under Upcoming appointments, labelled “The next scheduled visits across your hospital”. All five rows displayed Jan 1, 1, despite the workspace date being 26 December 2026. Leaving and reopening Overview repeated the same dates. Today's visits separately returned 22 scheduled visits for the current day. Future slots should take precedence over historical entries. The display alone cannot distinguish date formatting from selection of old records.

### 5. Upcoming appointments opens cancelled visits

With ten records per page, click View all in Upcoming appointments. The page had empty date and status controls and 4,316 appointments. Nine of the first ten were cancelled. Reopening the link produced the same mix. The expected destination is the remaining upcoming scheduled visits. An explicit label indicating the complete archive would also resolve the ambiguity.

### 6. Outstanding invoices includes settled and cancelled items

Click View all in Outstanding invoices. Set Records per page to 50. Billing opened with no status selected and 3,221 records. The first page contained 29 unpaid, 11 partial, five paid and five cancelled. Returning through Overview reproduced these counts. A collections view should keep only invoices with money still due.

### 7. Pending laboratory work opens cancelled orders

Click View all in Pending laboratory work. Set Records per page to 50. The first page contained 12 ordered, 24 sample collected and 14 cancelled orders across a queue of 1,414 records. Reopening the shortcut repeated the distribution. A pending work queue should exclude cancelled orders.

## Lower-priority interface issues

### 8. Cleared appointment filters return on refresh

From Overview, click View all under Today’s visits. Click Clear on Appointments. The count changed from 22 to 4,316, while the address retained the date and scheduled status. Reloading restored both filters and returned 22 again. This happened twice. The address should follow the cleared controls so refreshing reproduces the visible list. Filters work correctly before the refresh.

### 9. Directory page numbering starts at zero

Open [Patients](https://hms-medico-77w5.vercel.app/#patients). The first ten records showed Page 0 and Previous was disabled. Next showed Page 1 with ten different records. Previous returned the original ten. Changing page size to five also returned Page 0. Other modules start at Page 1. This is a numbering inconsistency. No missing records were observed.

### 10. An appointment draft remains over a different page

From Patients, use the sidebar to open Appointments. Click Book appointment, enter only a disposable reason, then choose Cancel and Keep editing. Use browser Back once. The heading and address switch to Patients while the appointment dialog stays open with its text intact. This happened twice. Cancel and Discard changes close the test draft.

A clearer behavior would preserve the current route until the user decides whether to leave the draft. The text was preserved. No appointment was booked. This is a navigation concern, and product intent needs confirmation.
