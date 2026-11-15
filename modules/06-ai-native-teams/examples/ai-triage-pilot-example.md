# Example — AI triage pilot (anonymized)

Problem:
- Analysis of one customer-escalation ticket took about 2 days
Build:
- Manager built a first version alone to learn the limits before asking the team to depend on it
- Retrieval over past tickets, internal docs, and release notes; an LLM does the first-pass analysis
Side-by-side check:
- For 2–3 days, compared each engineer's notes with the tool's analysis on the same tickets
Rollout:
- Demoed results; the tool became the starting point for every escalation
- Rule: the tool suggests, the engineer decides
Result:
- Triage dropped from about 2 days to about 30 minutes per ticket
What went wrong:
- Some analyses sent engineers in the wrong direction
- Fixes: lower temperature, smaller chunks, required citations so an engineer could check in a minute
What I'd do next time:
- Keep a fixed set of past tickets with known root causes and score every change against it, instead of a one-time check
