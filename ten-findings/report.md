# HMS Medico • Ten repeatable workflow issues

Repeated in Student Lab without saving changes. Counts may vary.

## Search and billing

1. **Billing** — Filter by partial. Compare Total with View. A ₹100 invoice with ₹40 paid shows ₹60 under both Total and Balance. Only Balance should decrease.
2. **Care team** — Filter Department by Cardiology. Three of four rows have other or blank departments. Searching the displayed department AA-AG-Cardio returns zero instead of two.
3. **Pharmacy** — Search Paracetamol, then apply Low stock. Nine matches expand to 490 rows instead of narrowing to four.

## Overview

4. **Upcoming appointments** — Inspect Visit dates. All five dates read Jan 1, 1 instead of future dates.
5. **Upcoming appointments** — Click View all. Nine of ten visits are cancelled instead of scheduled.
6. **Outstanding invoices** — Click View all. The first 50 include five paid and five cancelled invoices. Neither belongs in collections.
7. **Pending laboratory work** — Click View all. Fourteen of the first 50 orders are cancelled. Only pending work should appear.

## Navigation

8. **Today’s visits** — Click View all, Clear, then reload. The cleared filters return, hiding all but 22 of 4,316 appointments.
9. **Patients** — Click Next. The page counter advances from zero to one instead of one to two.
10. **Patients** — Navigate to Appointments, open Book appointment, type a reason, click Cancel, Keep editing, then Back. The booking dialog remains over Patients instead of keeping the draft on Appointments.
