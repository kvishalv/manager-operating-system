# Example — Guardrails for a payment investigation agent (anonymized)

Agent:
- Investigates a failed or disputed payment; must cite the records it used
Tools:
- Read-only: payment records, event history
- Irreversible: refund → always stops for human approval
Checks in code (not the prompt):
- Allowed tool? In scope? Supported by cited evidence?
- Every decision goes into an audit trail
What happened:
- Asked to investigate a failed payment, the agent decided a refund was next and tried to call the refund tool
- The harness blocked it: no approval
Question it raised:
- Would the controls still hold if a misleading instruction showed up in a customer message or a tool result?
Lesson:
- The model is the part that changes most often, so controls live in code that fails loudly
