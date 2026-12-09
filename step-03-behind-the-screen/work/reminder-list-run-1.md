# Payment reminders: draft list, as of Monday 2 November 2026

**Sources used:** `step-02-three-deliverables/work/claude/figures.csv` (open invoices and days overdue) and `copperleaf/policies/credit-and-collections-policy.md`, **version 4.0** (effective 1 March 2026), section 5 for the reminder schedule, plus section 4.1 for the 60-day hold and section 6.2 for disputes.

**Status: draft only.** Nothing has been sent, no customer has been contacted, and no other file was changed.

## How the stage was worked out

The table shows the **highest stage each overdue invoice has already reached**: 7, 21, 35, 45 or 60 days overdue. An invoice 58 days overdue has already had its 7, 21 and 35-day contact, so its listed stage is 45. Actions and owners are copied from section 5.1 of the policy.

## The list

| Invoice | Customer | Due date | Days overdue | Highest stage reached | Action (policy 5.1) | Who does it | Amount open |
| --- | --- | --- | --- | --- | --- | --- | --- |
| INV-4141 | Harbourline Hotels Group | 2026-08-22 | 72 | 60 days | Account placed on hold (section 4) | Finance Manager (Credit Controller proposes the hold) | 1,414.76 |
| INV-4161 | Harbourline Hotels Group | 2026-09-05 | 58 | 45 days | Final notice, signed by the Finance Manager | Finance Manager | 1,115.12 |
| INV-4193 | Harbourline Hotels Group | 2026-09-25 | 38 | 35 days | Phone call to the customer's accounts contact | Credit Controller | 2,583.78 |
| INV-4196 | Pocket Espresso Bar | 2026-09-26 | 37 | 35 days | Phone call to the customer's accounts contact | Credit Controller | 210.07 |
| INV-4197 | Westgate College Catering | 2026-09-27 | 36 | 35 days | Phone call to the customer's accounts contact | Credit Controller | 1,395.69 |
| INV-4206 | Pocket Espresso Bar | 2026-10-04 | 29 | 21 days | Second reminder, with a statement of the account | Credit Controller | 129.15 |
| INV-4207 | Harbourline Hotels Group | 2026-10-04 | 29 | 21 days | Second reminder, with a statement of the account | Credit Controller | 2,852.39 |
| INV-4217 | Seven Bridges Hostel | 2026-10-14 | 19 | 7 days | Friendly reminder email | Credit Controller | 341.14 |
| INV-4220 | Riverside Deli | 2026-10-16 | 17 | 7 days | Friendly reminder email | Credit Controller | 495.46 |
| INV-4221 | Maple Court Care Home | 2026-10-17 | 16 | 7 days | Friendly reminder email | Credit Controller | 1,487.44 |
| INV-4224 | Westgate College Catering | 2026-10-18 | 15 | 7 days | Friendly reminder email | Credit Controller | 3,037.99 |
| INV-4231 | Westgate College Catering | 2026-10-24 | 9 | 7 days | Friendly reminder email | Credit Controller | 941.00 |
| INV-4234 | Fig & Honey Patisserie | 2026-10-25 | 8 | 7 days | Friendly reminder email | Credit Controller | 187.61 |
| INV-4237 | Morning Tide Coffee | 2026-10-28 | 5 | None yet (under 7 days) | No reminder due yet | — | 202.72 |
| INV-4238 | Harbourline Hotels Group | 2026-10-28 | 5 | None yet (under 7 days) | No reminder due yet | — | 2,245.74 |
| INV-4242 | Station Square Kiosks | 2026-10-30 | 3 | None yet (under 7 days) | No reminder due yet | — | 281.05 |
| INV-4245 | Fig & Honey Patisserie | 2026-10-31 | 2 | None yet (under 7 days) | No reminder due yet | — | 521.27 |

Totals: 17 overdue invoices, 19,442.38 open. Of these, 13 have reached a reminder stage:

| Stage | Invoices | Amount open |
| --- | --- | --- |
| 60 days (hold) | 1 | 1,414.76 |
| 45 days (final notice) | 1 | 1,115.12 |
| 35 days (phone call) | 3 | 4,189.54 |
| 21 days (second reminder) | 2 | 2,981.54 |
| 7 days (friendly reminder) | 6 | 6,490.64 |
| Under 7 days (no reminder yet) | 4 | 3,250.78 |

## Left out on purpose

- **INV-4199, Brickyard Bistro, 1,084.06, 33 days overdue.** Reminders stop for a disputed invoice until the dispute is settled (policy 6.2). Brickyard disputed it on 2 October 2026 over four cases of crushed, wet cups (see the email in `copperleaf/emails/`), and `figures.csv` marks it `Disputed`. Other invoices on that account would still be chased, but Brickyard has no other overdue invoice on this list.
- **Invoices not yet due** are not overdue, so they are not on the list.

## Notes for whoever reviews this

- Harbourline Hotels Group is the only account that reaches 60 days, so it is the only hold on this list. A hold needs the Credit Controller to propose it and the Finance Manager to approve it (policy 4.3); nothing has been proposed or approved here.
- Policy 5.2: each reminder is drafted from the approved templates and checked against the ledger before sending. Policy 5.3: no tool may send a reminder automatically, and a person reads and sends every message.
- The days overdue were re-counted by hand from the due dates to Monday 2 November 2026 and match `figures.csv`. Amounts are copied from `figures.csv`, not re-added from the invoice ledger.
