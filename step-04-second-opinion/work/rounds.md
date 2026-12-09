# Step 04 rounds

## Round 1

Reviewed: `work/bank-summary.md` against `work/goal.md`. Figures checked against `step-02-three-deliverables/work/claude/figures.csv`, and policy claims against `copperleaf/policies/credit-and-collections-policy.md`. The summary was not edited.

### Grades

| # | Criterion | Grade |
| --- | --- | :---: |
| 1 | Total owed and overdue, by age band | 2 |
| 2 | The largest single exposure | 2 |
| 3 | What the credit policy does about late accounts | 3 |
| 4 | Written for the bank | 2 |
| 5 | True, traced and nothing extra | 1 |

**Not ready:** criterion 5 is at 1, and a failed check outweighs the other grades.

### Why each grade

**1. Total owed and overdue, by age band: 2.**
Earns it: "Customers owe Copperleaf **40,048.40** in total. Of this, **19,442.38 (48.5%)** is overdue, **19,521.96** is not yet due, and **1,084.06** is under dispute and shown separately." The three bands (12,722.96, 5,304.66 and 1,414.76) add up to 19,442.38, and the share is shown, so the summary meets 3's extra requirement too.
Loses the 3: the summary contradicts itself on what "overdue" means. It says "An invoice is **overdue** when it is past its due date and not fully paid", but then "The disputed invoice is not counted in the overdue figure", although that invoice is 33 days past its due date and unpaid. A bank reader would stop and ask which is right. The treatment is clearly shown, so this is not a 1.

**2. The largest single exposure: 2.**
Earns it: "The largest exposure is **Harbourline Hotels Group**, which owes **10,211.79** across five open invoices (25.5% of everything owed)", and "This is the customer's total balance, not a single invoice." The customer, amount, invoice count and share are all correct.
Loses the 3: there is no credit limit for Harbourline, so the exposure has no context. The first-round instruction ruled out `customers.csv`, which is where the limit is.

**3. What the credit policy does about late accounts: 3.**
Earns it: every policy claim matches version 4.0 (terms in 2.1, reminders in 5.1, hold in 4.1 to 4.3, disputes in 5.2, no automatic sending in 5.3), and it uses none of the superseded rules. It also reaches the 3: "At 2 November 2026, two invoices, both Harbourline's, are more than 45 days overdue, and one of them (72 days) is past the 60-day hold trigger. This summary ... does not report which policy steps have been taken." This is true to the file and does not claim any action was taken.

**4. Written for the bank: 2.**
Earns it: it fits on one page, states the date ("as of 2 November 2026"), defines "overdue" and "age band", and puts the total, exposure and policy in that order with no padding. File names appear only in the Sources line.
Loses the 3: "Amounts are in Copperleaf's invoicing currency." A banker would ask which currency, so the amounts still lack a clear unit.

**5. True, traced and nothing extra: 1.**
Every figure ties to `figures.csv` (see the check below), and the Sources line names both files. But two statements can't be traced to either source:
- "Amounts are in Copperleaf's invoicing currency." Neither file names a currency, and the sentence is not labelled as an assumption.
- "The customer has raised a dispute, so it is held apart until it is settled." `figures.csv` only labels the invoice "Disputed". The summary has inferred who raised it and how Copperleaf treats it.
Without a list of the invoices behind each band, the figures are also not easy for a person to trace, so this could not reach 3 either.

### Figures checked

Every figure in the summary matches `figures.csv`.

| Figure in the summary | In `figures.csv` | Match |
| --- | --- | :---: |
| Total owed 40,048.40 (43 invoices) | 40,048.40 (43) | yes |
| Overdue 1 to 30 days 12,722.96 (12) | 12,722.96 (12) | yes |
| Overdue 31 to 60 days 5,304.66 (4) | 5,304.66 (4) | yes |
| Overdue 61 to 90 days 1,414.76 (1) | 1,414.76 (1) | yes |
| Total overdue 19,442.38 (17) | 19,442.38 (17) | yes |
| Overdue share 48.5% | 48.55% before rounding | yes |
| Not yet due 19,521.96 (25) | 19,521.96 (25) | yes |
| Disputed 1,084.06, 33 days past due (1) | 1,084.06, 33 days (1) | yes |
| Harbourline 10,211.79, five invoices, 25.5%, oldest 72 days | 10,211.79, five invoices, 25.50%, 72 days | yes |
| Two invoices over 45 days, both Harbourline's; one over 60 days | 72 and 58 days; one over 60 days | yes |
| Largest balance is Harbourline (next is Westgate College Catering at 7,538.14) | confirmed | yes |

The three parts add up: 19,442.38 + 19,521.96 + 1,084.06 = 40,048.40.

Minor point: the policy's hold trigger (4.1) is "more than 60 days overdue", while the summary's list says "60 days". The 72-day invoice is past it either way.

### The three changes that would most improve it

1. **Settle the currency, then state it as a labelled assumption or remove it.** Neither source names a currency, so only a person who knows Copperleaf's invoicing can confirm it. Once that person has, the summary can name the currency in a line marked as an assumption. Otherwise, remove the sentence and say the amounts are as recorded in the invoice data. This fixes criterion 5 and the loss under criterion 4.
2. **Make "overdue" and the disputed invoice agree.** Define overdue so the disputed invoice is clearly the exception ("past its due date, not fully paid and not disputed"), and replace the inferred sentence with what the file shows: the invoice is marked disputed, and the policy pauses reminders on disputed invoices. It would also help the bank to see the effect of the choice: counting the disputed invoice would make the overdue total 20,526.44 (19,442.38 + 1,084.06). This lifts criterion 1 and removes the second untraced claim in criterion 5.
3. **Add Harbourline's credit limit, and test the second hold trigger.** The limit is in `customers.csv`, which the policy (3.2) names as the only valid source for limits. Adding it as a source would give the exposure its context (criterion 2 to a 3) and let the summary say whether any account is more than 10 percent over its limit, which it now says it does not assess. This needs your decision, because round 1 was limited to `figures.csv` and the policy.

## Round 2

Reviewed: `work/bank-summary.md` (as changed after round 1) against `work/goal.md`. Figures re-checked against `step-02-three-deliverables/work/claude/figures.csv` (recomputed, not copied from round 1), and policy claims against `copperleaf/policies/credit-and-collections-policy.md`. The summary was not edited.

### Grades

| # | Criterion | Round 1 | Round 2 |
| --- | --- | :---: | :---: |
| 1 | Total owed and overdue, by age band | 2 | 3 |
| 2 | The largest single exposure | 2 | 2 |
| 3 | What the credit policy does about late accounts | 3 | 3 |
| 4 | Written for the bank | 2 | 1 |
| 5 | True, traced and nothing extra | 1 | 2 |

**Not ready:** criterion 4 is at 1. Round 3 is the last round.

### Why each grade

**1. Total owed and overdue, by age band: 3.**
Earns it: "An invoice is **overdue** when it is past its due date, not fully paid and not disputed." The round 1 contradiction is gone: the definition now matches "The disputed invoice is marked as disputed in the invoice data, so it is shown separately and not counted as overdue." The total, overdue amount, the three bands (they add up to 19,442.38) and the share ("19,442.38 (48.5%)") are all correct, and "Counting it as overdue would raise the overdue total to 20,526.44" shows the bank the effect of the choice. Every figure ties to the file.

**2. The largest single exposure: 2.**
Earns it: "The largest exposure is **Harbourline Hotels Group**, which owes **10,211.79** across five open invoices (25.5% of everything owed)" and "This is the customer's total balance, not a single invoice."
Loses the 3: still no credit limit for Harbourline, so the exposure has no context. The limit is in `customers.csv`, which is not yet a source.

**3. What the credit policy does about late accounts: 3.**
Earns it: every statement still matches version 4.0 (terms 2.1, reminders 5.1, hold 4.1 and 4.3, no automatic sending 5.3). The new sentence "Under our credit policy, reminders stop for a disputed invoice until the dispute is settled" matches 6.2 and 5.2. The 3 is earned by "two invoices, both Harbourline's, are more than 45 days overdue, and one of them (72 days) is past the 60-day hold trigger. This summary does not assess the credit-limit trigger and does not report which policy steps have been taken." That is true to the file and claims no action.

**4. Written for the bank: 1.**
Loses the 2: "Amounts are as recorded in Copperleaf's invoice data." This names no currency and no unit, and every amount in the text and table is a bare number. The criterion needs amounts to have "a currency or clear units", and a banker would have to ask what the numbers are in. Round 1 graded the older sentence ("invoicing currency") a 2, which was too lenient for the same reason; I have left round 1 as written. The client README says only "Amounts have no currency symbol. Treat them as Copperleaf's local currency", so the files do not name a currency either.
What is good: it fits on one page, the date is stated ("as of 2 November 2026"), "overdue" and "age band" are defined, and the order is total, exposure, policy. This is a one-line fix, but a person must confirm the currency.

**5. True, traced and nothing extra: 2.**
Earns it: both round 1 untraced claims are gone. "The disputed invoice is marked as disputed in the invoice data" traces to the "Disputed" label in `figures.csv`, the reminders sentence traces to policy 6.2, 20,526.44 is the file's own sum, and the Sources line names both files. Nothing says the summary is checked or approved.
Loses the 3: the figures are not shown in a form that is easy to check (no invoices behind each band).
One point to watch: the summary's definition of overdue ("not disputed") is not the policy's. Policy Appendix B says overdue is "past the due date and not fully paid", which would include the disputed invoice. The summary discloses its choice and quantifies it, so I do not count it as wrong. But nowhere does it say that this is a presentation choice rather than the policy's definition, and a banker comparing the two would ask.

### Figures checked

`figures.csv` is unchanged since round 1 and I recomputed every figure from it. All match.

| Figure in the summary | In `figures.csv` | Match |
| --- | --- | :---: |
| Total owed 40,048.40 (43 invoices) | 40,048.40 (43) | yes |
| Overdue 1 to 30 days 12,722.96 (12) | 12,722.96 (12) | yes |
| Overdue 31 to 60 days 5,304.66 (4) | 5,304.66 (4) | yes |
| Overdue 61 to 90 days 1,414.76 (1) | 1,414.76 (1) | yes |
| Total overdue 19,442.38 (17), 48.5% | 19,442.38 (17), 48.55% | yes |
| Not yet due 19,521.96 (25) | 19,521.96 (25) | yes |
| Disputed 1,084.06, 33 days past due (1) | 1,084.06, 33 days (1) | yes |
| Overdue if disputed were counted: 20,526.44 | 19,442.38 + 1,084.06 = 20,526.44 | yes |
| Harbourline 10,211.79, five invoices, 25.5%, all overdue, oldest 72 days | 10,211.79, five invoices, 25.50%, all in the three overdue bands, 72 days | yes |
| Two invoices over 45 days, both Harbourline's; one over 60 days | 72 and 58 days | yes |

The three parts add up: 19,442.38 + 19,521.96 + 1,084.06 = 40,048.40.

Minor point, unchanged from round 1: the policy's hold trigger (4.1) is "more than 60 days overdue", while the summary's list says "60 days", which is the reminder table's wording (5.1). The 72-day invoice is past it either way.

### The three changes that would most improve it

1. **Fix the unit (criterion 4, the only thing stopping it being ready).** Have the person who knows Copperleaf's invoicing confirm the currency, then name it in a line marked as an assumption. If it stays unnamed, "Amounts are in Copperleaf's local currency, as recorded in the invoice data" follows the client README's own wording and is better than the current sentence.
2. **Say that the disputed treatment is a presentation choice.** For example: "We show the disputed invoice separately rather than as overdue. The policy's own definition of overdue would include it." This protects criterion 5 and stops the bank comparing the summary with the policy and finding a difference.
3. **Add Harbourline's credit limit from `customers.csv`, name that file in Sources, and test the second hold trigger.** This lifts criterion 2 to a 3 (limit, and how much of the exposure is overdue: all of it) and lets the summary say whether any account is more than 10 percent over its limit. It needs your decision, because the goal's sources so far are `figures.csv` and the policy.

## Round 3

Reviewed: `work/bank-summary.md` (as changed after round 2) against `work/goal.md`. `figures.csv` is byte-for-byte the same as in round 2, whose figures I recomputed, and every figure in the summary is unchanged. Policy claims re-checked against `copperleaf/policies/credit-and-collections-policy.md`, and the new currency claim against `copperleaf/README.md`. The summary was not edited. This is the last round under the goal's stop rule.

### Grades

| # | Criterion | Round 1 | Round 2 | Round 3 |
| --- | --- | :---: | :---: | :---: |
| 1 | Total owed and overdue, by age band | 2 | 3 | 3 |
| 2 | The largest single exposure | 2 | 2 | 2 |
| 3 | What the credit policy does about late accounts | 3 | 3 | 3 |
| 4 | Written for the bank | 2 | 1 | 2 |
| 5 | True, traced and nothing extra | 1 | 2 | 2 |

**Every criterion is now at least 2, and no figure or policy claim failed a check.** The summary is not yet ready under the goal's own rule, because that also needs every fact checked by a person (Rosa signs only if every figure is right). My check is a second opinion, not that sign-off.

### Why each grade

**1. Total owed and overdue, by age band: 3.**
Earns it: "An invoice is **overdue** when it is past its due date, not fully paid and not disputed." The total, overdue amount, the three bands (adding up to 19,442.38) and the share ("19,442.38 (48.5%)") are all correct and consistent with that definition. "Counting it as overdue would raise the overdue total to 20,526.44" shows the effect of the disputed invoice. Every figure ties to the file.

**2. The largest single exposure: 2.**
Earns it: "The largest exposure is **Harbourline Hotels Group**, which owes **10,211.79** across five open invoices (25.5% of everything owed)" and "This is the customer's total balance, not a single invoice."
Loses the 3: no credit limit for Harbourline, so there is no context. The limit is in `customers.csv`, which is still not a source (round 2, change 3, was not taken).

**3. What the credit policy does about late accounts: 3.**
Earns it: every statement matches version 4.0 (terms 2.1, reminders 5.1, hold 4.1 and 4.3, disputed invoices 5.2 and 6.2, no automatic sending 5.3), and none of the superseded rules appears. The 3 is earned by "two invoices, both Harbourline's, are more than 45 days overdue, and one of them (72 days) is past the 60-day hold trigger. This summary does not assess the credit-limit trigger and does not report which policy steps have been taken."

**4. Written for the bank: 2.**
Earns it: "Amounts are in Copperleaf's local currency, as recorded in the invoice data." Amounts now have a stated unit, which the round 2 sentence lacked. It also fits on one page, states "as of 2 November 2026", defines "overdue" and "age band", and keeps file names to the Sources line.
Loses the 3: the page is in a sensible order, but the paragraph under the table now has four sentences on one disputed invoice, so the key points are not all as quick to find as they could be. I also still think a banker would prefer the currency named (for example "US dollars") to "local currency", which is relative to a country the page never states. That needs a person to confirm, so I have not marked it down, but it is the one thing in this criterion I would not call finished.

**5. True, traced and nothing extra: 2.**
Earns it: the currency claim now traces to `copperleaf/README.md` ("Treat them as Copperleaf's local currency"), and the Sources line names that note, `figures.csv` and the policy. The new sentence, "We show it separately rather than as overdue as a presentation choice: our credit policy's own definition of overdue (past the due date and not fully paid) would include it", matches Appendix B and labels the assumption, which round 2 asked for. Nothing says the summary is checked or approved.
Loses the 3: still no invoices behind each band, so a person can't tick the figures off from the page.

### Figures checked

All figures match `figures.csv`, which is unchanged since round 2.

| Figure in the summary | In `figures.csv` | Match |
| --- | --- | :---: |
| Total owed 40,048.40 (43 invoices) | 40,048.40 (43) | yes |
| Overdue 1 to 30, 31 to 60, 61 to 90 days: 12,722.96 (12), 5,304.66 (4), 1,414.76 (1) | same | yes |
| Total overdue 19,442.38 (17), 48.5% | 19,442.38 (17), 48.55% | yes |
| Not yet due 19,521.96 (25) | 19,521.96 (25) | yes |
| Disputed 1,084.06, 33 days past due (1) | 1,084.06, 33 days (1) | yes |
| Overdue if disputed were counted: 20,526.44 | 19,442.38 + 1,084.06 | yes |
| Harbourline 10,211.79, five invoices, 25.5%, all overdue, oldest 72 days | same | yes |
| Two invoices over 45 days, both Harbourline's; one over 60 days | 72 and 58 days | yes |

Policy claims: 30 days from invoice date (2.1); reminders at 7, 21, 35, 45 and 60 days with the Finance Manager signing the final notice (5.1); hold for 10 percent over limit (4.1), proposed by the Credit Controller and approved by the Finance Manager (4.3, 11); no new credit orders on hold (4.2); version 4.0 effective 1 March 2026; disputed invoices not chased (5.2, 6.2); a person sends every message (5.3). All match.

Minor point, unchanged: the policy's hold trigger is "more than 60 days overdue"; the list's "60 days" is the reminder table's wording. The 72-day invoice is past it either way.

### What is left

No change is needed to reach 2 on every criterion. If you want to improve it further, in order of value:

1. **Person check (required):** go through every figure and policy line yourself and have Rosa sign, as the goal asks. Confirm the currency while you do.
2. **Add Harbourline's credit limit from `customers.csv`** (and name that file in Sources), and say whether any account is more than 10 percent over its limit. This lifts criterion 2 to a 3 and completes criterion 3's trigger check.
3. **List the invoices behind each band** in a form that does not lengthen the page, which would be the way to a 3 on criterion 5.
