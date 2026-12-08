# Payments received, week 44: summary for Rosa

**Prepared for:** Rosa, Finance Manager · **Period:** 26 to 30 October 2026 · **Status:** draft prepared by Claude, to be checked by a person (policy 10.4). Nothing has been applied, sent or changed.

## The numbers

| | Payments | Amount |
|---|---|---|
| Received in the file | 42 | 31,367.91 |
| Matched exactly (payer, invoice number and amount all agree) | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

A payment is "matched" only if the payer is the invoice's customer, the reference is the invoice number, and the amount equals what was open on that invoice before the week. Anything else is left unapplied under policy section 8.1. Full detail is in `payment-matches.csv`.

## Payments that need a person

Each of these is recorded in the unallocated payments account and is never applied by guesswork (policy 8.1). "What I think it is" is my inference from the files. Only the person who contacts the customer can confirm it.

| Payment | Payer, amount | What I think it is | What Rosa should do |
|---|---|---|---|
| PAY-9035 | Bluebell Tea House, 50.49 | A part-payment of INV-4247 (100.99 open), short by 50.50. | Leave unapplied. Ben asks Bluebell whether the rest is coming (8.2). |
| PAY-9036 | Station Square Kiosks, 401.05 | An over-payment of INV-4242 (281.05 open), over by 120.00. An email dated 30 October asks for the 120.00 to be refunded to new bank details and for the accounts email to be changed. | Hold the 120.00 unallocated (8.1). Do not refund or change anything on the strength of the email: a request combining new bank details with a refund is treated as possible fraud and reported to the Finance Manager the same day (9.4). Ben calls back on the number already on file (9.2); any refund goes only to the bank account on file and needs Rosa's approval (8.3). |
| PAY-9037 | Riverside Deli, 495.46 | Reference is "OCT STATEMENT", not an invoice number. The amount equals the open INV-4220 (495.46) exactly, but nothing in the payment says so. | Leave unapplied. Ben confirms with Riverside Deli which invoice it pays before anything is applied (8.1, 8.2). |
| PAY-9038 | Westgate College Catering, 2,838.61 | One transfer for two invoices, INV-4256 and INV-4197. Their open amounts total exactly 2,838.61, and Westgate's email of 29 October says the same split (1,442.92 and 1,395.69). The email is information only. | Leave unapplied. Rosa or Ben confirms the split with Westgate, then applies it by hand (8.1, 8.2). |
| PAY-9039 | Sunny Side Diner, 792.45 | A second payment of the same amount for INV-4215, which PAY-9001 already pays in full. A likely duplicate. | Leave unapplied. Treat as an overpayment: Ben confirms with Sunny Side Diner, and any refund needs Rosa's approval (8.1 to 8.3). |
| PAY-9040 | Quarry Lane Café, 152.91 | Payment for INV-4122, which is already paid in full (open amount 0.00). Likely a duplicate payment. | Leave unapplied. Ben confirms with Quarry Lane Café (8.1, 8.2); any refund needs Rosa's approval (8.3). |
| PAY-9041 | KESTREL EVENTS LTD, 640.00 | Not a customer in `customers.csv`, and the reference "KESTREL 2211" is not an invoice number. I can't tell whose money this is. | Leave unapplied. Ben finds out what it is for (8.2). Check the payer is not a new or renamed account before any contact. |
| PAY-9042 | Little Fern Café, 212.40 | Reference INV-9999 does not exist. Little Fern has no open invoice for 212.40, so I can't tell what it pays. | Leave unapplied. Ben asks Little Fern which invoice it meant (8.2). |

## Notes

- **Timing:** policy 8.2 gives the Credit Controller 5 working days to contact the customer about a payment we can't match.
- **Ledger basis:** `invoices.csv` shows the ledger before last week's payments, so "open" means open before these payments.
- **Checks I ran:** 42 payments, each once; matched plus needs-a-person is 42; matched and needs-a-person totals add to 31,367.91; no invoice is applied more than once. These are my own checks and should be repeated by a person before anything is applied.
