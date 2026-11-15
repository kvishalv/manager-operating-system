# Measuring output when the team uses agents

Counts like PRs, commits, and lines of code go up with agents. They no longer tell you much.

## Signals that still mean something
| Signal | Why it still works | This month |
|--------|-------------------|------------|
| Lead time: idea → in production | Measures the whole flow, not typing speed | |
| Change failure rate | Agent code that breaks shows up here | |
| Time to restore after an incident | Tests whether people understand what shipped | |
| Rework: changes reverted or rewritten within 30 days | Catches fast-but-wrong | |
| Review load per reviewer | Agents move the bottleneck to review | |
| Customer outcome the team owns | The reason the team exists | |

## Questions for the team
- Where did agents save the most time this month?
- Where did they cost time (wrong direction, extra review)?
- Is review becoming the bottleneck? Who is overloaded?

## Watch-outs
- Do not rank people by agent usage or output counts.
- A rising change failure rate with rising output means review is not keeping up.
