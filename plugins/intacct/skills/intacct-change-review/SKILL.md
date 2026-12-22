---
name: intacct-change-review
description: Find out who changed what in Sage Intacct and when, from the audit history. Use for unexpected changes, setup differences, vendor or bank detail changes, user and permission changes, and reviews before month-end or go-live.
---

# Review changes in Sage Intacct

1. Call `who_am_i` and state the company.
2. Agree on the period from the user's words. Convert it to UTC for `since` and `until`, and state both in the answer.
3. Call `what_changed`. Narrow it with `recordType`, `recordId` or `user` when the user named one.
4. Read further pages while `nextStart` is not null. If the period is too large to read completely, say what you read and what you did not.
5. Group the rows by record. One save in Intacct can create several rows, one per field.
6. Read the current record with `get_record` when the user needs to know if the change still applies.

## Answer

- Lead with the changes that matter: vendor and bank details, users and roles, closed periods, accounts, posted entries.
- For each: time, user, record, field, value before and after.
- `source` shows if the change came from the website or the API.
- Report what the history shows. Do not state a motive, and do not call a change wrong only because it is unusual.
