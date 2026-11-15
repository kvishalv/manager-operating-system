# Team AI working agreement

Write it with the team. Review it every quarter; the tools change faster than the agreement.

## 1) Ownership
- The person who merges the change owns it in production, whoever wrote it.
- "The agent wrote it" is never an incident root cause.

## 2) What agents may do here
| Work | Agent may draft | Agent may act alone | Human must review |
|------|-----------------|---------------------|-------------------|
| Tests, docs, refactors | | | |
| Feature code | | | |
| Migrations / schema | | | |
| Infra / config / secrets | | | |
| Anything that moves money or touches customer data | | | |

## 3) Review rules
- Reviewer reads agent-written code as if a new hire wrote it.
- Large agent PRs get split before review (max size: ___).
- The author can explain every line in the PR. If not, it does not merge.

## 4) Data and secrets
- Approved tools: ______
- Never paste into an unapproved tool: customer data, secrets, ______

## 5) Learning
- Juniors: one task per week done without an agent, then compared with the agent's version.
- Share one prompt, failure, or trick per week in ______ (channel / standup).

## 6) Review date
Next review: ______
