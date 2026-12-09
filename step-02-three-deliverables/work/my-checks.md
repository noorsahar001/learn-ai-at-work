# Instruction 9 — Verification Results

Report date used for every age: **Monday 2 November 2026**. Days overdue = 2 November minus the due date.

**How to read this file.** Everything below comes from reading the project's files and recalculating with a script (automated / document inspection by Claude). It does not replace the checks you must do yourself in the apps; those are listed at the end. Where a file or fact was not available, the check says NOT VERIFIED and nothing is guessed. This file was re-checked against the current memo and slides (the memo was edited after the previous version of this file; see `work/memo-rounds.md`).

**Files inspected:** `work/claude/figures.csv`; `work/claude/overdue-memo.docx` and `work/claude/monday-slides.pptx` (text, tables and chart data extracted; not opened in Word or PowerPoint); `copperleaf/invoices.csv`, `payments-week-44.csv`, `customers.csv`, `policies/credit-and-collections-policy.md`; `step-01-first-whole-job/work/claude/payment-matches.csv`; `work/memo-rounds.md`; `README.md` for this step.

**Files that do not exist:** `work/claude/aged-receivables.xlsx` (searched the whole repo for `*.xls*`: no matches) and `step-01-first-whole-job/work/my-checks.md`. This limits checks 1, 5 and 6, and the Riverside question.

---

## Check 1: Grand total

**Status: NOT VERIFIED** (the arithmetic on `figures.csv` passes; two of the three required comparisons cannot be made)

**What I inspected:** `figures.csv` (43 rows), `invoices.csv`, `payment-matches.csv`, the memo and the slides.

**Calculation / evidence:**
- Sum of `amount_open` over all 43 rows = **40,048.40**. No duplicate invoice numbers.
- Independent rebuild from source: open balance of every Open or Disputed invoice in `invoices.csv`, less the `amount_applied` of the 34 payments marked "matched" in `payment-matches.csv` (25,784.54), leaves 43 invoices totalling **40,048.40**. The set of invoice numbers and every amount agree with `figures.csv` row for row. None of the 34 matched invoices is in `figures.csv`.
- Bands from the CSV: Not yet due 19,521.96; 1-30 12,722.96; 31-60 5,304.66; 61-90 1,414.76; Over 90 0.00; Disputed 1,084.06. They add to 40,048.40.
- Memo total: 40,048.40. Slides total: $40,048.40 (slides 2 and 4). Both equal the CSV.
- **Instruction 3's reported total:** NOT VERIFIED. That was Claude's chat reply and is not saved in any project file. Please compare it with your thread.
- **The spreadsheet's grand total:** NOT VERIFIED. `aged-receivables.xlsx` does not exist.

**Mismatch with your expected figures:** the files give **40,048.40**, not 36,878.25. The gap is 3,170.15 = 281.05 (INV-4242) + 1,395.69 (INV-4197) + 1,442.92 (INV-4256) + 50.49 (PAY-9035 part payment on INV-4247); the arithmetic is exact. By band: Not yet due is 1,493.41 higher, 1-30 is 281.05 higher, 31-60 is 1,395.69 higher; 61-90 and Disputed match your expected figures. So the expected figures are consistent with PAY-9035, PAY-9036 and PAY-9038 having been applied (my inference from the arithmetic). The project files point the other way: `payment-matches.csv` marks all three "needs a person", and instruction 3 says to leave those unapplied. `figures.csv` follows that rule.

---

## Check 2: Three invoice ages

**Status: PASS**

**What I inspected:** due dates and the `days_overdue` and `age_band` columns of `figures.csv`.

| Invoice | Due date | My calculation to 2 Nov | CSV days | CSV band | Result |
| --- | --- | --- | --- | --- | --- |
| INV-4251 (not yet due) | 6 Nov 2026 | due 4 days after the report date, so -4 | -4 | Not yet due | Agrees |
| INV-4224 (overdue 1-30) | 18 Oct 2026 | 13 days to 31 Oct + 2 = 15 | 15 | 1-30 | Agrees |
| INV-4141 (oldest overdue) | 22 Aug 2026 | 9 (to 31 Aug) + 30 (Sept) + 31 (Oct) + 2 = 72 | 72 | 61-90 | Agrees |

- INV-4141 is the oldest overdue: the largest `days_overdue` in the file is 72 (INV-4199, disputed, is 33).
- Beyond the three required, a script recalculated all 43 rows and bands: **0 mismatches** (INV-4199 is labelled "Disputed" by design).
- Observation, not an error: not-yet-due invoices carry negative `days_overdue` values (for example -4) rather than 0 or blank.

---

## Check 3: Matched payments

**Status: PASS** (within the limit below)

**What I inspected:** `payments-week-44.csv` (42 payments received 26-30 October, i.e. last week), `payment-matches.csv` (34 matched, 8 needs a person), `invoices.csv`, `figures.csv`.

**Evidence for two invoices:**
- **INV-4118** (Station Square Kiosks): `invoices.csv` shows 511.09, 0.00 paid, Open. PAY-9016 (29 Oct, reference INV-4118, 511.09) is "matched" with 511.09 applied. INV-4118 is **not** in `figures.csv`.
- **INV-4200** (Brickyard Bistro): `invoices.csv` shows 1,271.27, 0.00 paid, Open. PAY-9022 (27 Oct, reference INV-4200, 1,271.27) is "matched" with 1,271.27 applied. INV-4200 is **not** in `figures.csv`.
- Wider: all 34 matched invoices are absent from `figures.csv`.

**Limit:** the only evidence of payment is the payments file and the step 01 matches. There is no bank statement, so I verified that the project's records agree with each other, not that the money arrived.

---

## Check 4: Disputed invoice INV-4199

**Status: PASS** for `figures.csv` (but see check 6: slide 2 counts it as overdue)

**What I inspected:** `figures.csv`, `invoices.csv`, the memo and the slides.

- **Own line:** a single row, with `age_band` = "Disputed", not in any age band.
- **Excluded from overdue bands:** the 1-30, 31-60 and 61-90 totals (12,722.96 + 5,304.66 + 1,414.76 = 19,442.38) do not include it.
- **Amount:** `figures.csv` 1,084.06 = `invoices.csv` 1,084.06, 0.00 paid, status Disputed (Brickyard Bistro). No payment in `payments-week-44.csv` references it. 33 days past a 30 Sep due date is correct.
- The memo keeps it separate (1,084.06). The slide 3 chart shows it as its own "Disputed" category.

---

## Check 5: Spreadsheet formulas

**Status: NOT VERIFIED**

**What I inspected:** the whole repo for any spreadsheet file.

**Evidence:** there is no `aged-receivables.xlsx` or any other `.xls*` file in the repo, so there is no Summary sheet and no formula for me to read. I have not assumed it exists or uses formulas. If the file is saved elsewhere, give me its path and I will inspect it.

---

## Check 6: Compare all three deliverables

**Status: FAIL** (slides disagree on the overdue total; the sheet is missing)

| | `figures.csv` | Memo | Slides |
| --- | --- | --- | --- |
| Total owed | 40,048.40 | 40,048.40 | $40,048.40 |
| Overdue total | 19,442.38 (1-90 days, disputed separate) | 19,442.38 | **$20,526.44** (slide 2) |

- **Mismatch:** slide 2 says overdue is $20,526.44 and "Includes $1,084.06 that is disputed". 19,442.38 + 1,084.06 = 20,526.44. The CSV and memo keep the disputed invoice out; the slide counts it. The slide is the one that differs. It also says "51% of the total", which is 20,526.44 / 40,048.40.
- Otherwise the slides recompute correctly from the CSV: slide 3 chart values (19,521.96 / 12,722.96 / 5,304.66 / 1,414.76 / 1,084.06) and invoice counts (25 / 12 / 4 / 1 / 1; 43 invoices; 19 customers); slide 4 top five (Harbourline 10,211.79, Westgate 7,538.14, The Lantern Room 6,484.91, Maple Court 2,417.84, Saltmarsh Inn 2,157.01; together 28,809.69, 72%) with the overdue column; slide 5 amounts.
- **Currency:** slides use "$"; the memo and CSV show no symbol; the brief uses £.
- **The spreadsheet's totals:** NOT VERIFIED (file missing), so I cannot say that all three agree with the sheet.

---

## Check 7: Policy claims in the memo

**Status: FAIL** (one claim does not match the cited section as worded; others are ambiguous or imprecise)

**What I inspected:** every policy citation in the current `overdue-memo.docx` against `credit-and-collections-policy.md`.

**Incorrect, unsupported or ambiguous:**
1. **Incorrect as worded (minor).** "INV-4141 has been over 60 days since 21 Oct" (cites 4.1). Due 22 Aug, so on 21 Oct it was *exactly* 60 days overdue. Section 4.1 says "more than 60 days", true from 22 Oct. Table 5.1 says hold at "60", so acting from 21 Oct is defensible under 5.1, but the wording does not match 4.1.
2. **Ambiguous (policy conflict).** The memo says the hold is "12 days" behind. That follows 5.1 (60 days, 21 Oct). Under 4.1's "more than 60" it would be 11. The policy's own wording differs between 4.1 and 5.1; Rosa should say which applies.
3. **Imprecise citation.** "If confirmed, INV-4197 is paid and should not be chased (8.1, 8.2)". Sections 8.1 and 8.2 cover recording and contacting about an unmatched or over-payment. The rule that a reminder is never sent for a paid invoice is 5.2, which is not cited there.
4. **Unsupported by the cited section.** "approve the hold Ben proposes (4.3)": 4.3 names roles (the Credit Controller proposes, the Finance Manager approves), not people. The policy does not say who Ben is, so this part is not supported by the policy itself.
5. **Loose citation.** "which earlier reminders went out (5.2)": 5.2 says reminders are checked against the ledger and never sent for paid, credited or disputed invoices; it does not set a record-keeping requirement. Reasonable, but 5.1 is the schedule being referred to.

**Confirmed correct against the policy text:**
- 4.1 and 4.2: hold at more than 60 days overdue or more than 10 percent over limit; no new credit orders while on hold. The memo's statement that no over-limit trigger applies is right: Harbourline 10,211.79 of 25,000, Westgate 7,538.14 of 15,000, Pocket Espresso 339.22 of 1,500, Brickyard 1,880.25 of 6,000 (limits from `customers.csv`, the only valid source under 3.2).
- 4.3 and 11: the owner is told the same day of a hold when the limit is above 10,000; Harbourline's is 25,000. Final notice is signed by the Finance Manager (5.1, 11).
- 5.1: reminders at 7, 21, 35 and 45 days, hold at 60.
- 5.2 and 6.2: no reminders on a disputed invoice; other invoices on the account still chased (Brickyard's other invoice is not yet due).
- 5.3: nothing is sent automatically.
- 6.1: the memo only says logging "is not shown in the files", which is accurate.
- Dates recomputed from due dates and correct: INV-4141 final notice 6 Oct (27 days), INV-4161 20 Oct (13 days), hold 21 Oct (12 days), INV-4161 reaches 60 days 4 Nov, INV-4193 call 30 Oct and notice 9 Nov, INV-4197 call 1 Nov and notice 11 Nov, INV-4196 call 31 Oct and notice 10 Nov.
- Amounts in the memo: Westgate overdue 5,374.68 (3 invoices), Pocket Espresso 339.22 (2), Harbourline 10,211.79 (all five overdue), "just over half" (52.5%), the eight smaller invoices total 9,472.18 and are 8 to 29 days overdue, "eight payments wait for a person" (8, totalling 5,583.37), PAY-9038 2,838.61 names INV-4197 and INV-4256.
- Note: `customers.csv` shows Harbourline as "Active - under review"; the memo does not mention it (not a policy claim).

---

## Final Result

- **Total still open:** **40,048.40** (43 invoices), including the disputed 1,084.06. Excluding the disputed invoice: 38,964.34.
- **Total overdue (1-90 days, disputed separate):** **19,442.38**. Including the disputed invoice it would be 20,526.44.
- **Riverside payment treatment:** **left unapplied.** PAY-9037 (495.46, reference "OCT STATEMENT") is "needs a person" in `payment-matches.csv`, and INV-4220 (495.46) is still open in `figures.csv` in the 1-30 band. The files do not support the "applied to INV-4220" figures (11,946.45 and 36,382.79). The unapplied-Riverside expected figures (36,878.25 and 17,765.64) are not reproduced either, because they also assume PAY-9035, PAY-9036 and PAY-9038 were applied (see check 1). I did not adjust any figure to fit.
- **Do the three deliverables agree?** **No.** Total owed agrees in the CSV, memo and slides (40,048.40). The overdue total does not: CSV and memo 19,442.38, slides 20,526.44. The sheet could not be compared (missing).

**Done by me (document inspection only):** checks 2, 3 and 4 passed; checks 6 and 7 found issues; checks 1 and 5 are NOT VERIFIED in part or in full.

**Remaining checks that need you:**
1. Make or locate `aged-receivables.xlsx`, then confirm its grand total, click a band total on the Summary sheet and read the formula bar (check 5), and compare its totals with the memo and slides (checks 1 and 6).
2. Compare the total Claude reported in your instruction 3 reply with 40,048.40 (check 1).
3. Open the memo and slides in Word and PowerPoint (or Pages / Keynote): confirm the memo is one page and the slide 3 chart displays properly. I read their text and data only, not how they look.
4. Decide whether the slides use "$" or "£", and fix slide 2's overdue figure (20,526.44 vs 19,442.38).
5. Decide whether PAY-9035, PAY-9036, PAY-9038 and Riverside's PAY-9037 stay unapplied. There is no step 01 `my-checks.md` showing any decision of yours.
6. Ask Rosa which policy reading applies to the 60-day hold (4.1 "more than 60" or 5.1 "60"), and ask Rosa or Ben whether the Harbourline notices, the hold, the earlier reminders and the dispute log have been done. Decide whether to fix the citation points in check 7.
7. Do the book's Check yourself round and the other submission items (NOTES.md, hours, reflection), and review, commit, tag and push in GitHub Desktop yourself.
