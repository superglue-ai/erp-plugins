---
name: intacct-reports
description: Financial statements and analysis from Sage Intacct, such as P&L, balance sheet, trial balance, aging, spend by vendor, revenue by customer, trends, budget and variance questions, and month-end review. Use when the user asks for totals, comparisons or reports from Sage Intacct.
---

# Report from Sage Intacct

1. Call `who_am_i` and state the company.
2. Agree on the period. If the user names a fiscal period, read its dates from `general-ledger/reporting-period` with the fields `id`, `startDate`, `endDate` and `status`. Otherwise use calendar dates and say so.
3. Choose the tool:
   - P&L, balance sheet, trial balance: `get_account_balances`. `splitBy` gives months, quarters or one dimension in one call. A balance sheet split by period shows the balance at the end of each period; the other statements show the movement in it. For a trial balance, give `fiscalYearStart` when the fiscal year does not start on 1 January.
   - Open payables or receivables by days overdue: `get_aging`.
   - Any other total, ranking or trend: `summarize_records`. Leave out drafts and reversed records with a `state` filter, and sum a base currency field or group by the currency.

- When `nextStart` is not null, call again with it before you add up or list all rows. Totals always cover everything.

4. Read single records with `query_records` only to explain a number.

## Rules

- Balances are debit minus credit. Show income, liabilities and equity as positive amounts in a statement, and say so.
- Default is the Accrual book, ledger entries only: drafts and entries that wait for approval are left out. Adjustments, eliminations and tax are in books of their own. When `availableBooks` lists more, say which ones you used.
- `difference` must be `0.00`. If it is not, say that the result is incomplete, for example because the user may not see all locations.
- `earningsOfEarlierYears` in a trial balance is profit of earlier years that no closing entry moved to equity.
- `earningsNotYetInEquity` is profit that no closing entry moved to equity. Show it as a line in equity.
- Aging shows what is open now. It cannot show an earlier date.
- Aging leaves out credits, adjustments and advances that are not applied. `notPostedYet` waits for approval. Say both when they matter.
- State the company, period, book and currency with every report.
- Lead with what a finance reader needs: the result, the largest changes and the reason you can prove. Mark a guess as a guess.
