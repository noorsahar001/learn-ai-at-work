I recomputed every figure from figures.csv and checked each policy statement against version 4.0. The numbers are right. The problems are in how overdue is defined and presented, what is missing for a bank reader, and a conflict in the goal.

Checked and correct (high confidence)

The total owed is 40,048.40 across 43 invoices.
The overdue bands are 12,722.96 (12 invoices), 5,304.66 (4) and 1,414.76 (1). They sum to 19,442.38, which is 48.5% of the total.
Not yet due is 19,521.96 (25 invoices) and disputed is 1,084.06 (1 invoice). The three positions sum to the total.
Harbourline owes 10,211.79 across 5 invoices (25.5%), all overdue, the oldest at 72 days.
The alternative overdue total of 20,526.44 is correct.
Every invoice's days overdue is consistent with 2 November, and every invoice has 30-day terms.
The policy steps, hold triggers, approvers and "reminders stop on disputes" all match version 4.0.
2 November 2026 is a Monday.

Problems

(Accepted) Two definitions of "overdue".  
Quote: "An invoice is overdue when it is past its due date, not fully paid and not disputed."
The policy (Appendix B) defines overdue as "past the due date and not fully paid", with no dispute exclusion. The summary admits this later. A banker will see two definitions, and the headline 48.5% depends on the non-policy one.
The policy definition gives 20,526.44, which is 51.3% of the total. The summary gives the amount but not the percentage, so the more conservative figure isn't visible at a glance.
The treatment is labelled, which satisfies criterion 5. The wording "as a presentation choice" will prompt questions, which cuts against criterion 4.
Confidence: high that it is confusing. Medium on whether it fails the criterion.
(Accepted) No currency stated. 
Quote: "Amounts are in Copperleaf's local currency, as recorded in the invoice data."
A bank cannot read "local currency" without knowing the country. Criterion 4 asks for a currency or clear units. The README the summary cites for the currency was not provided, so I can't verify that either.
Confidence: high that this is a gap.
(Accepted) The Sources line conflicts with criterion 4. 
Quote: "figures.csv (step-02-three-deliverables/work/claude/), … copperleaf/README.md"
Criterion 4 scores 1 for "file names" a banker would have to ask about. Criterion 5 requires a Sources line naming the files. The goal contradicts itself here.
The internal folder path and the "Money" note are not meaningful to a bank. Plain descriptions such as "Copperleaf's invoice ledger at 2 Nov 2026" would still be traceable.
Confidence: high on the conflict. The fix is a judgment call for the person signing.
(Accepted) The policy-trigger statement is incomplete. 
Quote: "two invoices, both Harbourline's, are more than 45 days overdue, and one of them (72 days) is past the 60-day hold trigger."
That is accurate, but it omits the 35-day phone-call trigger. Four accounts have invoices past 35 days: Harbourline (58 and 38), Pocket Espresso Bar (37) and Westgate College Catering (36). The 21-day trigger is also passed by several accounts.
Criterion 3 asks "whether any account has reached a policy trigger … and which", so the omission matters for the "exceeds" grade.
Confidence: high on the facts, medium on whether it is required.
(Accepted) The hold wording could mislead. 
The summary says the invoice is "past the 60-day hold trigger" and then "does not report which policy steps have been taken". A bank may read this as "Harbourline should be on hold, and Copperleaf won't say whether it is". That is honest, but it invites the obvious question.
The policy is also slightly inconsistent: the table says hold "at 60" and section 4.1 says "more than 60". This doesn't change the result for 72 days.
Confidence: medium.
(Checked, not a problem) Criterion 2 "exceeds" is not met, and can't be checked. 
customers.csv was not provided, and the summary gives no credit limit for Harbourline or any other customer. It says it does not assess the credit-limit trigger.
That is honest and fine for a 2. If the grader gave a 3 on criterion 2, it is unsupported.
Confidence: high.
(Accepted) One-page fit is unverified. The text is roughly 450 words with a table, so it is probably one page.
Nobody has checked a rendered page, and criterion 4 hinges on it. Confidence: low to medium.
(Checked, not a problem) Grades are not in what I was given. I only have the goal and the summary, so I can't review the other AI's grades or quotes. By my reading, criteria 1, 2, 3 and 5 are at least a 2 on the content. Criterion 4 is at risk from points 1 to 3 above.
(Checked, not a problem) Nothing here is claimed as checked or approved. That is correct, and it is a pass on criterion 5. A person still has to check every figure before Rosa signs.
