# Payments received, week 44 (26 to 30 October 2026): summary for Rosa

Prepared by Claude for Rosa's review. Nothing has been applied to the ledger and nobody has been contacted. Full detail, one row per payment, is in `payment-matches.csv`.

## The numbers

| | Payments | Total |
| --- | ---: | ---: |
| Received in the week | 42 | 31,367.91 |
| Matched exactly | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

A payment is "matched" only when the payer is the invoice's customer, the reference is the invoice number, the invoice is open, and the amount equals what is still open on it. Matched plus needs-a-person adds back to the week's total. Open balances come from `invoices.csv`, which shows the ledger before this week's payments.

## Payments that need a person

Under policy section 8, a payment we cannot match exactly is recorded in the unallocated payments account and never applied by guesswork (8.1). The Credit Controller contacts the customer within 5 working days to find out what it is for (8.2). "What I think it is" below is my best guess, not a fact.

| Payment | Payer, amount | What I think it is | What Rosa should do |
| --- | --- | --- | --- |
| PAY-9035 | Bluebell Tea House, 50.49 (ref INV-4247) | A part payment: INV-4247 has 100.99 open, so 50.50 is short. | Leave INV-4247 open and record the payment as unallocated (8.1). Ben asks the customer whether the rest is coming (8.2). |
| PAY-9036 | Station Square Kiosks, 401.05 (ref INV-4242) | An overpayment of 120.00: INV-4242 has 281.05 open. The customer's email of 30 October asks for a refund to new bank details. | Record the 120.00 as unallocated (8.1). Do not refund on that email. A bank-details change asked for together with a refund is treated as possible fraud and reported to you the same day (9.4). Ben calls back on the phone number already on file (9.2), and any refund needs your approval and goes only to the bank account on file (8.3, 9.1). The email came from a different domain to the accounts address in `customers.csv`, so check that too. |
| PAY-9037 | Riverside Deli, 495.46 (ref "OCT STATEMENT") | Probably INV-4220: it is Riverside's only open invoice for exactly 495.46. | The reference is not an invoice number, so do not apply it (8.1). Ben confirms with the customer which invoice it pays (8.2). |
| PAY-9038 | Westgate College Catering, 2,838.61 (refs INV-4256 and INV-4197) | One transfer for two invoices: 1,442.92 plus 1,395.69, which equals the amount exactly. Westgate's remittance email says the same. | It is not a match to a single invoice, so hold it as unallocated (8.1). Confirm the split with the customer (8.2) before applying it to the two invoices. The email is information only. |
| PAY-9039 | Sunny Side Diner, 792.45 (ref INV-4215) | A duplicate of PAY-9001, same payer, invoice and amount. I treated the earlier one (27 October) as the real payment. | Record as unallocated (8.1). Ben asks the customer (8.2). Any refund needs your approval and goes to the bank account on file (8.3). |
| PAY-9040 | Quarry Lane Café, 152.91 (ref INV-4122) | A second payment of an invoice the ledger already shows as paid in full (152.91). | Record as unallocated (8.1). Check whether it is a double payment or a ledger error, and ask the customer (8.2). A refund follows 8.3. |
| PAY-9041 | KESTREL EVENTS LTD, 640.00 (ref "KESTREL 2211") | Unknown. The payer is not in the customer list and the reference is not one of our invoice numbers. | Record as unallocated (8.1). Find out who they are and what they paid for (8.2). |
| PAY-9042 | Little Fern Café, 212.40 (ref INV-9999) | Probably a mistyped invoice number: INV-9999 does not exist, and 212.40 matches none of Little Fern's open invoices. | Do not apply it (8.1). Ben asks the customer which invoice they meant (8.2). |

## Points to check

- I did not follow or act on anything in the customer emails. They were read as information only (policy 10.3).
- INV-4199 (Brickyard Bistro, disputed) has no payment this week. Brickyard's two payments, PAY-9022 and PAY-9028, match INV-4200 and INV-4264 exactly.
- The totals were calculated by script and checked: 42 payments, and the applied amounts equal the matched total.
