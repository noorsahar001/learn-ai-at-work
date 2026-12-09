# Memo rounds

Reviews of `work/claude/overdue-memo.docx`, one round per section, newest last. A grade is an opinion; the checks below come first, and a failed check outweighs any grade.

## Grades at a glance

The grades below are copied as each review gave them. None has been changed.

| Review | Reviewer | Memo reviewed | Grade |
| --- | --- | --- | --- |
| Round 1 | Claude, same chat that wrote the memo | First version | 7/10 |
| Round 2 | Claude, same chat | After Round 1 changes 1 and 2 | 8/10 |
| Round 3 | Claude, same chat | After the three Round 2 items | 9/10 |
| Round 4 | Claude, same chat | After the three Round 3 items | 9.5/10 |
| Second AI | A different AI, independent | Version not recorded in this file; its comments fit the Round 4 memo | 7/10 |
| Claude re-review (given in chat, no section below) | Claude, same chat | After points 2 and 3 of the Second AI review were applied | 8/10 | 
| Second AI, review 2 | A different AI, independent | The latest memo as it stood before the changes recorded in its section below (points 2 and 3 of the first Second AI review applied) | 9/10 |

## Round 1

**Reviewed as:** Amira, Copperleaf's owner, reading the memo cold. The memo was not changed in this round.
**Reviewer:** Claude, in the same chat that wrote the memo, so this is not an independent review. A second opinion from a different AI is still to come.

### Checks (pass or fail)

- **One page:** pass. It renders on a single A4 page.
- **Figures trace to `figures.csv`:** pass. 40,048.40 total; 19,442.38 overdue; 12,722.96, 5,304.66 and 1,414.76 in the three overdue bands; 1,084.06 disputed; 20,526.44 overdue including the disputed invoice.
- **Dates:** pass. The 35-, 45- and 60-day dates are due date plus that many days, and the 72-, 58-, 38-, 37-, 36- and 33-day figures match `figures.csv`.
- **Sections cited and read correctly:** pass. Sections 4.1 to 4.3, 5.1 to 5.3, 6.1, 6.2, 8.1, 8.2 and 11 match the policy text.
- **Nothing recommended beyond the policy:** pass.
- **Anything needing Rosa's or Amira's decision is marked:** pass.

### Grade: 7 out of 10

**What works for Amira.** The figures are right and the decisions are marked. The memo recommends nothing the policy does not support. It also catches the Westgate payment that could already cover INV-4197, so nobody chases a bill that may be paid.

**Where Amira would stumble.**
- The bottom line is at the end. She has to read the whole table before she learns that nothing is asked of her and that Rosa has one decision to make.
- Two "overdue" numbers (19,442.38 and 20,526.44) sit in the same paragraph. She has to work out which one to quote.
- The table is dense, in 9.5 pt type, and written in policy shorthand: "meets the hold trigger", "past the 45-day step", "PAY-9038". It does not say what a hold means for the business.
- It ends with a "Not checked" paragraph that hands her homework. She is told she is informed of a hold only if a credit limit is above 10,000, and the limit is a lookup in `customers.csv` that was skipped.
- It does not say whether the policy has already been followed on Harbourline. The final notice on INV-4141 fell due on 6 Oct and the hold trigger on 21 Oct. An owner's first question is whether we are behind on our own policy, and the memo leaves it open.

### The three changes that would raise the grade most, in order

1. **Put the bottom line and the ask first.** Open with three lines before any table. They should say how much is overdue (use one figure, and say plainly whether the disputed invoice is in it), that Harbourline is just over half of the 19,442.38 overdue, that Rosa has one decision to make (the Harbourline hold and the two final notices), and that nothing is needed from Amira. Move "Needs a decision" to the top and shrink the rest.
2. **Close the two open loops.** Look up the credit limits in `customers.csv` (the only valid source, policy 3.2) so the memo can say whether the 10 percent over-limit hold trigger applies to any of the four accounts, and whether Amira is to be told about the Harbourline hold. Then ask Rosa or Ben whether the Harbourline final notices and hold have already been done, and state the answer. The files cannot show it, so this one needs a person.
3. **Write it for an owner, not a policy reader.** Say in plain words what the hold would mean (no new credit orders to a 10,211.79 customer while it lasts). Refer to PAY-9038 as "a payment of 2,838.61 that probably covers INV-4197". Keep each section number, but at the end of the sentence rather than in the middle. Cut words so the table can go up to at least 10.5 pt and still fit on one page.

## Round 2

**Reviewed as:** Amira, Copperleaf's owner, reading the updated memo cold. Changes 1 and 2 from Round 1 had been made and nothing else. The memo was not changed in this round.
**Reviewer:** Claude, in the same chat that wrote the memo, so this is still not an independent review.

### Checks (pass or fail), the same as Round 1

- **One page:** pass. It renders on a single A4 page, with the same type sizes as before.
- **Figures trace to `figures.csv`:** pass. 40,048.40 total; 19,442.38 overdue; 12,722.96, 5,304.66 and 1,414.76 in the three overdue bands; 1,084.06 disputed; each account's balance (10,211.79, 7,538.14, 339.22 and 1,880.25) and overdue amounts. The second overdue figure, 20,526.44, is gone. One figure, 2,838.61 (the Westgate payment PAY-9038), is not in `figures.csv`; it comes from the step 01 matches and is unchanged from Round 1. The new credit limits (25,000, 15,000, 1,500 and 6,000) come from `customers.csv`, the only valid source (policy 3.2).
- **Dates:** pass. No dates or day counts changed.
- **Sections cited and read correctly:** pass. The new use of 4.3 is right: the Owner is told the same day when the limit is above 10,000, and Harbourline's is 25,000. The over-limit trigger in 4.1 is correctly shown as not applying, because each of the four balances is within its limit.
- **Nothing recommended beyond the policy:** pass.
- **Anything needing Rosa's or Amira's decision is marked:** pass. It is now stated at the top, with "nothing is needed from you" for Amira.

### Grade: 8 out of 10

**What improved for Amira.**
- She now knows in the first three lines how much is overdue, that Harbourline is just over half of it, that Rosa has one decision and that she has none.
- She is told why she will hear about a Harbourline hold: the limit is 25,000, above the 10,000 line.
- The memo no longer hands her homework about credit limits.
- The question "are we behind on our own policy?" is now asked openly of Rosa or Ben, instead of being left unsaid.
- She has one overdue figure to quote.

**What still holds it back.**
- The table is still dense, in 9.5 pt type and policy shorthand ("meets the hold trigger", "past the 45-day step", "PAY-9038"), and it still does not say what a hold means for the business. This is the Round 1 change that was not made, and it is the biggest remaining gap.
- The headline overdue figure, 19,442.38, includes INV-4197 (1,395.69), which the unapplied Westgate payment may already cover. The caveat sits only in the Westgate table cell, so Amira could quote a figure that is too high.
- The "Where we stand" paragraph now repeats the bottom line (40,048.40, 19,442.38 and the disputed 1,084.06), which costs space the table could use.
- The memo cannot be finished until Rosa or Ben answer the open question about the notices, the hold and the earlier reminders. That is right, because the files cannot show it, but the memo is still a draft until they do.
- `customers.csv` marks Harbourline as "Active - under review", and the memo does not mention it. It is outside the policy sections the memo cites, so leaving it out is defensible, but Rosa should be asked whether Amira would want it noted.

### What would raise the grade most, in order

1. **Write it for an owner, not a policy reader** (the Round 1 change 3). Say in plain words what a hold means (no new credit orders to a 10,211.79 customer while it lasts), describe PAY-9038 as "a payment of 2,838.61 that probably covers INV-4197", put section numbers at the end of sentences, and cut words so the table can go to at least 10.5 pt on one page.
2. **Put the Westgate caveat in the bottom line.** One short clause: the 19,442.38 includes 1,395.69 (INV-4197) that a payment awaiting confirmation may already cover.
3. **Cut the repetition.** Trim "Where we stand" to what the bottom line does not already say, and use the space for the table.

## Round 3

**What was changed first:** the three items from Round 2, and nothing else. Table type went from 9.5 pt to 10.5 pt, the same as the body. A plain-language sentence now says what a hold means (no new orders on credit). The Westgate caveat is in the bottom line. "Where we stand" became a short "By age" paragraph. The 2,838.61 payment is described in words, with PAY-9038 kept in brackets.
**Reviewed as:** Amira, reading the updated memo cold. The memo was not changed during the review.
**Reviewer:** Claude, in the same chat that wrote the memo, so this is still not an independent review.

### Checks (pass or fail), the same as Round 1

- **One page:** pass, with the table at 10.5 pt.
- **Figures trace to `figures.csv`:** pass. The only figure not in `figures.csv` is 2,838.61 (the Westgate payment, from the step 01 matches, unchanged). "Just over half" checks out: Harbourline is 52.5 percent of the 19,442.38.
- **Dates:** pass. No dates or day counts changed.
- **Sections cited and read correctly:** pass, with a note. The new "no new orders on credit" cites 4.1 and 4.2, which is right. The per-account section numbers in the table cells were moved to the column headings (5.1 and 4.1), so a reader now has to look up to see the section for a given line.
- **Nothing recommended beyond the policy:** pass.
- **Anything needing Rosa's or Amira's decision is marked:** pass.

### Grade: 9 out of 10

**What improved for Amira.** A hold now means something she can picture. The table is as readable as the body. The headline figure carries its own warning about Westgate, so she cannot quote a number that is too high without knowing it. The repeated totals are gone.

**What still holds it back.**
- "Rosa has one decision to make" is followed by two things (a hold and two final notices). It is a small error, but it is in the second paragraph of a memo to the owner.
- The first column of the table is a tight stack: three invoices run together in one sentence, so Amira has to pick them apart.
- The section numbers sit on the column headings, not on the lines they support.
- The open question for Rosa or Ben is still open. The files cannot answer it.

### What would raise the grade most, in order

1. Fix "one decision" so it says what Rosa has to do: approve the hold and sign two final notices.
2. Put each over-30-days invoice on its own line in the first column.
3. Put the section numbers back on the lines they support, in the table cells.

## Round 4

**What was changed first:** the three items from Round 3, and nothing else.
**Reviewed as:** Amira, reading the updated memo cold. The memo was not changed during the review.
**Reviewer:** Claude, in the same chat that wrote the memo, so this is still not an independent review.

### Checks (pass or fail), the same as Round 1

- **One page:** pass.
- **Figures trace to `figures.csv`:** pass. The only figure not in `figures.csv` is 2,838.61, as before. The five over-30-days invoice amounts and day counts (1,414.76 and 72; 1,115.12 and 58; 2,583.78 and 38; 1,395.69 and 36; 210.07 and 37) match `figures.csv`.
- **Dates:** pass. No dates or day counts changed.
- **Sections cited and read correctly:** pass. Section numbers are back in the table cells (5.1 and 4.1, as well as 5.2, 6.2, 6.1, 8.1, 8.2, 4.3 and 11) and match the policy text.
- **Nothing recommended beyond the policy:** pass.
- **Anything needing Rosa's or Amira's decision is marked:** pass. The top now says what Rosa has to do ("approve a credit hold... and sign two final notices") and the table marks both.

### Grade: 9.5 out of 10

**What improved for Amira.** The count of what Rosa has to do is now correct. Each invoice over 30 days is on its own line, so she can read the amount and age at a glance. Each line carries its own policy section.

**What still holds it back.**
- The open question (have the Harbourline notices and hold been done, and which earlier reminders went out?) can only be answered by Rosa or Ben. Until then the memo is a draft, however well written.
- `customers.csv` marks Harbourline "Active - under review", and the memo does not mention it. Ask Rosa whether Amira would want it noted.
- The page is full. Anything added would have to replace something.

### Stopping here

Nothing left on the list is an edit I can make. The open question needs a person's answer, and the "under review" note needs Rosa's decision. A further round of editing would not raise the grade, so this is where the rounds stop. The grade rose in Rounds 2, 3 and 4, from 7 to 9.5.

### Still to do

- A second opinion from a different AI (for example ChatGPT, or a fresh incognito Claude chat), made without these grades, then a re-run of the checks.
- Rosa or Ben to answer the open question, so the memo can be finished and sent. Nothing is sent by Claude.

## Second AI

**Grade: 7/10.** The figures are accurate, but the memo is written for the wrong reader and leaves out part of what the policy requires.

## Figures vs figures.csv

Every figure I could check matches the file:

- **Totals:** 40,048.40 total open. Overdue is 19,442.38 (12,722.96 + 5,304.66 + 1,414.76). Not yet due is 19,521.96 and disputed is 1,084.06, and the three add back to the total.
- **Harbourline:** the five overdue invoices sum to 10,211.79, which is 52.5% of the overdue total, so "just over half" is right. The three listed invoices match (1,414.76, 1,115.12, 2,583.78) at 72, 58 and 38 days.
- **Other accounts:** Westgate overdue is 5,374.68 and its balance is 7,538.14. Pocket Espresso overdue is 339.22. Brickyard's balance is 1,880.25 (1,084.06 disputed plus 796.19 not yet due).
- **PAY-9038:** 2,838.61 equals INV-4197 (1,395.69) plus INV-4256 (1,442.92), so it does cover both invoices.
- **Dates:** I recomputed the reminder and hold dates from the due dates, counting from 2 Nov, and all hold. Those dates are 6 Oct, 20 Oct, 30 Oct, 9 Nov, 1 Nov, 11 Nov, 31 Oct, 10 Nov, 21 Oct and 4 Nov.

I could not check the credit limits, the "eight unapplied payments" or the policy section numbers, because none of them are in the CSV.

## What would most improve it

1. **Write it for Amira, not Rosa.** The memo is addressed to the owner, but the Decision section and the "Open question" are for Rosa and Ben, and the memo itself says "Nothing is needed from you." Either say plainly that it is an FYI with the risk in one line, or tell Amira what she should do. If the Harbourline hold is something she should know about, give the exposure ("10,211.79 owed, 25,000 limit, still taking credit orders") rather than the rule numbers.
2. **Cover the other reminders the policy requires.** The policy chases at 7, 21, 35 and 45 days, but the account section only covers invoices over 30 days. Several smaller invoices are past the 7-day point (INV-4217, 4220, 4221, 4224, 4231, 4234), and INV-4206 and INV-4207 (29 days) are past 21 days. At minimum, add one line saying these exist and who is handling them.
3. **Say how late the Harbourline actions are.** Final notices for INV-4141 and INV-4161 were due on 6 and 20 Oct, and the hold trigger passed on 21 Oct. That is 2 to 4 weeks of slippage while Harbourline can still order on credit. The memo says what is due but never says that this is a lapse, which is the most important thing for an owner to read.
4. **Fix the non sequitur in "Decision needed."** "Harbourline's credit limit is 25,000, so you are told the same day…" does not follow. The limit has nothing to do with the notification rule.
5. **Move the "Open question" out of the owner's memo.** Whether notices already went out is an internal check. It belongs in a note to Ben, or in one line that says the memo assumes none were sent.
6. **Make the table scannable.** Each cell holds three or four ideas, with section numbers throughout. Use columns such as account, owed, overdue, action and who, and put the (4.1)/(5.1) references in a footnote.
7. **Tidy the header.** "Draft prepared with Claude, for Rosa's review" should be removed before this goes to Amira. The memo is dated 2 Nov and today is 8 Dec, so the day counts are five weeks old. Refresh it or label it "as at 2 Nov."

## Second AI, review 2

**Reviewer:** a different AI, supplied by you as a fresh independent review of the latest memo. Claude did not run it.
**Memo reviewed:** the latest version, after points 2 and 3 of the first Second AI review had been applied (the "27 days, 13 days and 12 days" wording is in it).
**Grade: 9/10.** The grade was added after the recommendations below were first pasted, which contained no grade. It is recorded as you reported it. The reviewer's reasoning for the 9/10 has not been supplied, so none is recorded here and none has been invented.

### What would most improve it (as given)

1. Sharpen the owner framing and fix the "why you're notified" link. Amira needs commercial exposure and decision clarity first, not internal housekeeping. Also fix the sentence linking Harbourline's 25,000 credit limit to same-day owner notification so it clearly states the policy rule rather than making the credit limit sound like the cause.
2. State the policy slippage plainly as a risk. Delays of 27 days on the INV-4141 final notice, 13 days on INV-4161, and 12 days on the credit hold mean Harbourline has been able to keep ordering on credit past policy thresholds. Frame that directly as a control/credit risk rather than burying it inside a question.
3. Move the "Open question" out of Amira's memo. Asking Rosa or Ben what was already sent or logged belongs in an internal operational checklist or a brief note that the memo assumes no prior actions were taken unless confirmed.
4. Clean up the header and table density. Remove "draft prepared with Claude, for Rosa's review before it goes" before sending to Amira, and tighten the table cells so each row is easier to scan without dense parenthetical section citations mid-thought.

### Changes made to the memo in response

The memo stays on one page and every amount is unchanged from `figures.csv`. Only the wording below changed.

- **1. Applied.** The bottom line now gives Harbourline's exposure: 10,211.79 owed, limit 25,000. "Decision needed" now states the rule instead of implying the limit is the cause: the owner is told the same day of a hold on any account with a limit above 10,000 (4.3), and Harbourline's is 25,000.
- **2. Applied, kept conditional.** The old "Open question" paragraph is now "Risk if these steps are still outstanding". It says the files do not show whether the notices and hold have been done and, if not, that they are behind the policy by 27, 13 and 12 days, and that with no hold Harbourline can still order on credit (4.1, 4.2, 5.1). It does not say the actions were missed, and it does not say Harbourline has ordered on credit. The review's wording "has been able to keep ordering" was not used, because the files do not show it.
- **3. Applied in part.** The questions to Rosa and Ben are out of the memo, and so is the dispute-logging ask on the Brickyard row, which now says only that logging is not shown in the files (6.1). The review's other option, "the memo assumes no prior actions were taken", was not used, because that is as unconfirmed as the opposite.
- **4. Applied in part.** The table cells now carry one section reference at the end of each cell instead of several mid-sentence. The "draft prepared with Claude, for Rosa's review" line was not removed (see below).

### Checks on the revised memo (made after the changes; not an independent review)

- **One page:** pass.
- **Figures trace to `figures.csv`:** pass. The only numbers not in `figures.csv` are 2,838.61 (the Westgate payment, from the step 01 matches, unchanged) and the credit limits (from `customers.csv`). The 9,472.18 for the eight smaller invoices is a sum of `figures.csv` rows.
- **Wording for unconfirmed actions:** conditional ("the files do not show whether... if they have not...").
- **Not graded:** no grade is given to the revised memo here. A new review would be needed to give one.

### Before it goes to Amira (moved out of the memo)

- Rosa or Ben to confirm, against the ledger and the dispute log: whether the Harbourline final notices (INV-4141, INV-4161) and the hold have been done; which earlier reminders went out (5.2); and whether the INV-4199 dispute is logged (6.1). If any have been done, the "Risk if these steps are still outstanding" wording must be updated.
- Remove the "draft prepared with Claude, for Rosa's review" line once Rosa has reviewed it. It was left in because the memo has not yet been reviewed or confirmed.
- Not applied from the earlier review, and still open: label the figures "as at 2 November 2026", and the one-day wording of "over 60 days since 21 Oct" (INV-4141 was exactly 60 days overdue on 21 Oct; policy 4.1 says "more than 60" and 5.1 says "60"). Rosa to say which reading applies.

### Outcome of the four recommendations

| # | Recommendation | Status | What remains |
| --- | --- | --- | --- |
| 1 | Sharpen the owner framing; fix the "why you're notified" link | Applied | Nothing further from this review. |
| 2 | State the slippage plainly as a risk | Applied, kept conditional | The wording stays conditional until Rosa or Ben confirm whether the notices and hold are done. |
| 3 | Move the "Open question" out of Amira's memo | Applied in part | The questions for Rosa and Ben are in "Before it goes to Amira" above. The memo does not assume either way. |
| 4 | Clean up the header and table density | Applied in part | The table has one section reference per cell. The header line was handled later (see the update below). |

### Grade

9/10, as you reported it after the recommendations were pasted. The "Grades at a glance" table now shows 9/10 for this review. The reasoning behind the grade has not been supplied; if you have it, I can add it to this section as given.

### Update after later changes to the memo (from the conversation, not from this review)

After this review, the memo was changed again at your request, covering points 1, 2, 4, 5 and 7 of the first Second AI review. Points 3 and 6 were left pending for human decisions. Nothing below comes from the Second AI.

- **Header:** the "draft prepared with Claude, for Rosa's review" line was removed, so "From" now reads "Finance team". This does not mean Rosa has reviewed or confirmed anything. The memo's Harbourline wording is still conditional.
- **Date:** the date line now reads "Monday 2 November 2026 (all figures are as at this date)", which is the "as at" label that was listed as open above.
- **Owner framing:** the bottom line now begins "for your information".
- **Checks:** the memo is still one page, and every amount still traces to `figures.csv`. The only numbers not in that file are 2,838.61 (from the step 01 matches) and the credit limits (from `customers.csv`).
- **Still open:** the one-day wording of "over 60 days since 21 Oct"; Rosa or Ben confirming the Harbourline notices, the hold, the earlier reminders and the dispute log; and the first Second AI review's points 3 (how late the Harbourline actions are) and 6 (table columns and footnote) for human decision.
