# From transaction to ledger: the account posting flow

In Workday Financials, most users never pick a ledger account. They enter an operational transaction, for example a supplier invoice or an expense report, and Workday derives the accounting.

```mermaid
flowchart LR
  T[Operational transaction<br/>supplier invoice, expense report, customer invoice] --> W[Worktags on each line<br/>cost center, spend category, project]
  W --> R[Account posting rules<br/>spend category or revenue category to ledger account]
  R --> J[Accounting journal<br/>debits and credits with worktags]
  J --> L[Ledger balances<br/>by company, account, period and worktags]
  L --> P[Reporting and planning<br/>trial balance, Adaptive actuals load]
```

## Key points
- **Spend categories and revenue categories** describe what was bought or sold. Posting rules translate them to ledger accounts. This keeps users away from the chart of accounts.
- **Worktags flow from the transaction line to the journal line**, which is why the worktag set on a transaction matters for reporting.
- **One posting rule change affects every future transaction** of that type. Test rule changes in a non-production tenant first.
- **Manual journals** are still needed for accruals, reclasses and adjustments. They are also the main target of journal review. See the journal review agent in [finance-ai-agents](https://github.com/krishnafitech/finance-ai-agents).

## How this affects planning
The planning tool loads ledger balances, not transactions. If a spend category maps to the wrong ledger account, the planning actuals are wrong even though the transaction looks right. When an actuals break appears in planning, check the posting rule before the integration.
