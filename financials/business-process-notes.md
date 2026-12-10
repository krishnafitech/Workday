# Business process notes for finance configuration

Workday runs most finance activity through business processes: a defined set of steps such as initiation, approvals, reviews and to-dos. Getting these right decides how fast close and approvals move.

## Design questions
1. Who initiates each process, and from which role?
2. Which steps are approvals, and which are only reviews or notifications?
3. Which conditions route a step, for example amount thresholds or specific companies?
4. What happens when an approver is absent? Is delegation set up?
5. Which steps can be skipped for integrations or system users?

## Rules I follow
- Route by role, not by named person, so changes in people do not break the process.
- Keep approval chains short. Each extra step adds days to close.
- Use conditions instead of copying whole processes for each company.
- Test each condition with a transaction just below and just above the threshold.
- Review processes after go-live using the time each step takes, then remove steps that add no control.

## Common finance processes to design
| Process | Typical approval logic |
|---|---|
| Supplier invoice | Cost center manager, plus finance above an amount |
| Expense report | Manager, plus audit sampling |
| Journal entry | Accounting manager, plus a second review for large or manual entries |
| Requisition | Budget owner by cost center, plus procurement above an amount |
| Customer invoice | Billing review for adjustments and credits |

## Note
Configuration options differ by release and tenant. Check the Workday documentation and your tenant before applying these notes.
