# Example — Decision log: removing standing access (anonymized)

Context: hundreds of staff and engineers could create orders and payments in any customer account, at any time, with no reason recorded. A misuse incident made it urgent. Engineers still needed the access for data fixes during incidents.

| Date | Decision | Options considered | Why | Owner |
|------|----------|--------------------|-----|-------|
| Week 0 | Ship v1 in 2 sprints, not wait for a full design | (A) full redesign first (B) narrow fast fix, adjust after launch | Customers were losing money and trust; the change was easy to adjust and we could watch it closely | Me |
| Week 0 | Staff it with 1 senior staff engineer | (A) a full squad (B) one senior engineer + agreement from 2 owning teams | The hard part was agreement with the owning teams, not the amount of code | Me |
| Week 0 | Second login + stated reason + time-boxed session (30 min, up to 2 h) | (A) remove access (B) approval ticket per request (C) just-in-time session | Engineers needed fast access in incidents; the check took under a minute | Senior staff eng |
| Week 1 | Alert on sessions past their limit; leadership dashboard of requests, grants, denials, actions | (A) logs only (B) alerts + dashboard | Leadership needed to see it working, not trust it | Senior staff eng |
| After launch | Add role-based access | (A) keep fixed approver list (B) roles managers can delegate | Managers needed to give access to their own team | Me |

Result: nobody had standing access after launch; no new misuse cases in the following months.

Lesson: talk to the people who use the access before the design. Role-based access would have been in v1.
