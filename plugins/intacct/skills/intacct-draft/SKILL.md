---
name: intacct-draft
description: Create draft records in Sage Intacct, such as journal entries, accruals, reclassifications, bills, invoices, purchase orders, sales orders and expense reports. Use when the user wants to enter, book or create something in Sage Intacct.
---

# Save a draft in Sage Intacct

1. Call `who_am_i` and state the company. If `maySaveDrafts` is false, tell the user that this connection can only read, and that they can connect again and allow drafts.
2. Call `describe_record_type` for the type. `canSaveDraft` must be true. Read a similar earlier record with `get_record`: it shows which dimensions, terms and accounts this company uses.
3. Look up each ID with `query_records`. Ask when a vendor, account, amount, date or dimension is not clear. Do not choose one silently.
4. For a bill, query `accounts-payable/bill` for the same vendor and bill number first, because the bill may exist.
5. Show the full record in the chat: company, type, header fields, and a table of lines with IDs and names, dimensions and amounts. Ask the user to confirm.
6. After a clear yes, call `save_draft` with exactly what you showed. Amounts are text with a dot, for example `1250.00`. If anything changes, show it again first.
7. Give the user the `url` that opens the record in Intacct. Say that it is a draft that a person still has to post or submit.

## Results

- `state` is not `draft`: tell the user at once and give the link.
- `alreadySaved: true`: the same record was saved before, and no second one was created. Use `saveAgain` only when the user wants two equal records.
- An Intacct error: nothing was saved. Explain the reason, correct the record and confirm it with the user again.
- "May or may not exist": search for the record before you save again.

Payments, refunds and advances are not possible here. The user enters them in Intacct.
