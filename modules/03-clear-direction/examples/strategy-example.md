# Example — Strategy one-pager (anonymized)

Current reality:
- On-call load up 30% and latency regressions visible weekly
Goal:
- Reduce P95 latency by 20% and cut paging by 30% in 10 weeks
Key moves:
1) Instrument top 3 endpoints
2) Add circuit-breaker + retries
3) Build weekly reliability review
Not doing:
- No feature work in service X during the sprint
Metrics:
- P95, error rate, pages/week
