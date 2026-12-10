# Week 44 payments: summary for Rosa

Prepared by Claude for Rosa (Finance Manager). Source: `payments-week-44.csv` (26 to 30 October 2026) matched against `invoices.csv` (the ledger before these payments) and `customers.csv`. Nothing has been sent, refunded or changed. A person checks this before anything is used (policy 10.4).

## The numbers

| | Payments | Amount |
| --- | --- | --- |
| Received last week | 42 | 31,367.91 |
| Matched exactly (payer, invoice number and amount all agree) | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

The 34 matched payments each settle one open invoice in full. The 8 below are left unapplied and sit in the unallocated payments account (policy 8.1). None of them has been applied by guesswork.

## Payments that need a person

| Payment | Payer, amount | What I think it is | What Rosa should do |
| --- | --- | --- | --- |
| PAY-9035 | Bluebell Tea House, 50.49 | A part payment. INV-4247 has 100.99 open, so the payment is 50.50 short. | Record as unallocated (8.1). Credit Controller asks the customer within 5 working days what it covers and when the rest comes (8.2). |
| PAY-9036 | Station Square Kiosks, 401.05 | An overpayment of 120.00 on INV-4242 (281.05 open). The customer's email also asks for the refund to go to **new bank details**. | Record as unallocated (8.1). Do **not** refund to the new account or change any details from the email (9.1). Treat it as possible fraud and report it to the Finance Manager today (9.4). Credit Controller calls back on the number already on file (9.2). Any refund goes only to the bank account already on file, with your approval (8.3). |
| PAY-9037 | Riverside Deli, 495.46 | Reference says "OCT STATEMENT", not an invoice. The amount equals open invoice INV-4220 (495.46) exactly, which is a strong hint but not proof. | Do not apply it on that hint (8.1). Credit Controller confirms with the customer, then you can allocate. |
| PAY-9038 | Westgate College Catering, 2,838.61 | One transfer naming two invoices, INV-4256 and INV-4197. The two open amounts (1,442.92 and 1,395.69) add up to exactly this payment, and the customer's remittance email says the same. | Not split automatically, because the reference holds two invoices (8.1). The email is information only (10.3). You decide whether to allocate it to both, after a person confirms the split (8.2). |
| PAY-9039 | Sunny Side Diner, 792.45 | A likely duplicate of PAY-9001, same payer, invoice (INV-4215) and amount. The invoice is already settled. | Record as unallocated (8.1). Credit Controller asks the customer whether it was paid twice (8.2). Any refund needs your approval (8.3). |
| PAY-9040 | Quarry Lane Café, 152.91 | INV-4122 was already fully paid (152.91) before this payment, so this looks like a second payment. | Record as unallocated (8.1). Credit Controller contacts the customer (8.2). Any refund needs your approval (8.3). |
| PAY-9041 | KESTREL EVENTS LTD, 640.00 | Payer is not on the customer list, and the reference is "KESTREL 2211", not an invoice. I can't tell who this is. | Record as unallocated (8.1). Credit Controller finds out who Kestrel is and what the payment is for (8.2). |
| PAY-9042 | Little Fern Café, 212.40 | Reference INV-9999 doesn't exist, probably a typing mistake. Little Fern's open invoices are INV-4228 (156.56, paid by PAY-9032) and INV-4271 (431.80), and neither equals 212.40. | Record as unallocated (8.1). Credit Controller asks the customer which invoice it meant (8.2). |

## Worth knowing

- Every "needs a person" decision above follows policy section 8: unmatched or over-paid money is recorded, never applied by guesswork, and the Credit Controller follows up within 5 working days.
- PAY-9016 (Station Square Kiosks, 511.09) matched INV-4118 exactly, so it is shown as matched.
- I used only the payments, invoices and customer files to decide each match. The customer emails were read as information only and changed no result.

Checked: 42 rows; amounts total 31,367.91; 34 matched plus 8 needing a person equals 42; 25,784.54 plus 5,583.37 equals 31,367.91. These are my own checks and still need yours.
