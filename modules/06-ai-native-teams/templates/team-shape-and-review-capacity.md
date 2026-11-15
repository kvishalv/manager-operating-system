# Team shape and review capacity

When agents write most of the code, review and verification become the limit. Plan them like on-call.

## 1) Today
- People on the team: ___ (senior/staff: ___, mid: ___, junior: ___)
- Average agent workflows each person runs at once: ___
- PRs opened per week: ___ · PRs reviewed per week: ___
- Median time a PR waits for review: ___
- Who does most of the reviews: ___

## 2) Where is the bottleneck?
- [ ] Writing (rare now)
- [ ] Review: PRs wait; a few seniors review everything
- [ ] Verification: tests, evals, or staging can't keep up
- [ ] Decisions: work waits on product or design calls
- [ ] Integration: changes collide across teams

## 3) Options
| Option | Helps when | Cost |
|--------|-----------|------|
| Spread review across more people | A few seniors are overloaded | Juniors need review training |
| Smaller PRs, split before review | Large agent PRs stall | Discipline in the working agreement |
| Better automated checks (tests, evals, linters) | Reviewers catch the same things repeatedly | Upfront time |
| Pods of 2–4 with one tech lead each | Team over ~8 and coordination is slow | Needs strong TLs |
| Fewer parallel agent streams per person | Rework and broken builds rising | Lower raw output |

## 4) Span check (for managers of managers)
- Reports per manager today: ___
- Is the manager still able to do weekly 1:1s and real coaching? Y / N
- If the team shrinks or spans widen, what will the manager stop doing? ______

No research supports one right span. Decide from what your managers can actually sustain.

## 5) Decision
We will: ______ · Review again on: ______
