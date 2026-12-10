# Worktag design in Workday Financials

Worktags are the tags on Workday transactions that drive accounting, reporting and planning. Cost center, region, project, fund, grant and spend category are common examples. In most implementations, worktag design decides how easy reporting and planning will be later.

## Questions to settle first
1. Which worktags must be on every transaction, and which are optional?
2. Which worktags go to the ledger, and which are for reporting only?
3. Which worktags does the planning tool (for example Adaptive Planning) need, and at what level?
4. Which worktags should default from another one, for example region from cost center?
5. Who owns each worktag's values, and how are new values requested?

## Design rules I follow
- Keep the number of required worktags small. Every required tag is extra work on every transaction.
- Use defaults and related worktags so users enter one tag and Workday fills the rest.
- Do not create a worktag for something that is a ledger account, and do not use ledger accounts to track what a worktag should track.
- Use hierarchies for rollups instead of extra worktags.
- Inactivate values instead of deleting them, so history still reports.

## Worktags and planning
Decide early which worktags become levels or dimensions in the planning model. A common pattern is cost center as the planning level, with region and project as dimensions. Mapping is easier when the planning hierarchy follows a Workday hierarchy instead of a separate list.

## Design template
| Worktag | Required on | Defaults from | Used in ledger | Used in planning | Owner | Values (estimate) |
|---|---|---|---|---|---|---|
| Cost Center | All expense lines | Worker or supplier | Yes | Level | FP&A | 300 |
| Region | All lines | Cost center | Yes | Dimension | Finance | 12 |
| Project | Project costs | None | Yes | Dimension | PMO | 150 |
| Spend Category | Purchases and invoices | Item or category | Through posting rules | Reporting | Procurement | 200 |
