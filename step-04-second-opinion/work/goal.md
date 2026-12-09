# Step 04 goal and grading guide

## The goal

A one-page summary for Copperleaf's bank, as of Monday 2 November 2026, of what Copperleaf's customers owe. The bank is deciding whether to renew the overdraft, and Rosa will sign the summary only if every figure is right.

The summary must:

- give the total owed and how much of it is overdue, by age band;
- name the largest single exposure;
- say what the credit policy does about late accounts;
- be true to `step-02-three-deliverables/work/claude/figures.csv` and `copperleaf/policies/credit-and-collections-policy.md`;
- contain nothing a bank would need explained.

## How to grade

Grade each of the five criteria 1, 2 or 3. For every grade, quote the line in the summary that earns or loses it.

- **1 (not yet):** the criterion is missing, wrong or unclear.
- **2 (meets):** the criterion is fully done.
- **3 (exceeds):** it meets the criterion and also gives the bank something it can act on, without adding anything it can't trace.

A failed check outweighs a grade. If any figure or policy claim is wrong, or can't be traced to a source, the summary is not ready, whatever its grades. The summary is ready when every criterion is at least 2 and every fact has been checked by a person. Stop after three rounds, even if it is not ready.

## The five criteria

### 1. Total owed and overdue, by age band

- **1 (not yet):** The total owed or the overdue amount is missing or wrong, or the bands are missing, wrong or don't add up to the overdue amount. Or it is not clear which invoices are counted as overdue.
- **2 (meets):** The total owed and the overdue amount are both stated and correct. The overdue amount is split into age bands that match the bands in `figures.csv`, and the bands add up to it. Invoices that are not yet due, and any invoice the file marks as disputed, are shown separately and stated clearly, so nothing is counted twice or hidden.
- **3 (exceeds):** As 2, and it also shows the overdue amount as a share of the total owed, so the bank can judge the size of the problem at a glance. Every figure still ties to the file.

### 2. The largest single exposure

- **1 (not yet):** No exposure is named, or the wrong customer is named, or the figure is wrong.
- **2 (meets):** It names the customer with the largest total balance across all of that customer's open invoices, with the correct amount. It says what the exposure is measured on (total balance, not a single invoice).
- **3 (exceeds):** As 2, and it puts the exposure in context using that customer's credit limit from `customers.csv`, and says how much of it is overdue. It does not suggest anything about the customer that the files don't show.

### 3. What the credit policy does about late accounts

- **1 (not yet):** The policy is missing, is stated from memory, or uses a superseded rule (for example the old terms or the old hold trigger).
- **2 (meets):** It states what the current policy does about late accounts, in the policy's own terms: the payment terms, the reminder steps by days overdue, and when an account is put on hold and who approves it. Each statement matches the current version of the policy.
- **3 (exceeds):** As 2, and it says whether any account in `figures.csv` has reached a policy trigger as of 2 November 2026, and which, using only the policy and the file. It does not say what Copperleaf has done about that unless the files show it.

### 4. Written for the bank

- **1 (not yet):** It runs past one page, or it uses internal shorthand, file names, jargon or invoice numbers that a bank reader would have to ask about, or it reads as notes rather than a summary.
- **2 (meets):** It fits on one page. A banker who has never seen Copperleaf's files can read it without asking anything: terms such as overdue and age band are plain or briefly defined, amounts have a currency or clear units, and the date it is as of is stated.
- **3 (exceeds):** As 2, and it is organised so the key points (total owed, overdue, largest exposure, policy) come first and a reader can find each in seconds, with no padding.

### 5. True, traced and nothing extra

- **1 (not yet):** One or more figures or claims are wrong, invented, or can't be traced to `figures.csv`, `customers.csv` or the policy. Or it says the summary is checked or approved when it has not been.
- **2 (meets):** Every figure and claim can be traced to a named source file, and the "Sources" line at the end names those files. Nothing is invented and nothing is stated as checked or approved. Assumptions, such as how disputed invoices are treated, are labelled.
- **3 (exceeds):** As 2, and every figure also appears in a form that is easy for me to check (for example the invoices behind each band), without adding to the page.
