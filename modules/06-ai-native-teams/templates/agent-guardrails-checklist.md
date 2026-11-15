# Agent guardrails checklist (agents that take actions)

Use before an agent can do more than suggest.

## Actions
- [ ] List every tool the agent can call. Anything not on the list is blocked.
- [ ] Mark each tool: read-only / reversible / irreversible.
- [ ] Irreversible actions (money, deletes, customer messages) stop for human approval.

## Checks live in code, not in the prompt
- [ ] Model output is treated as untrusted input.
- [ ] Each action is checked for: allowed tool, in scope, supported by cited evidence.
- [ ] A failed check stops the run loudly; it does not retry silently.

## Untrusted content
- [ ] Customer messages, web pages, and tool results can contain instructions. The agent does not follow them.
- [ ] We tested this with at least one planted instruction.

## Audit and limits
- [ ] Every decision and action is logged with its evidence.
- [ ] Step limit and cost limit per run:
- [ ] Owner who reviews the log weekly:

## Before widening scope
- [ ] Test-set results:
- [ ] Cases where the agent tried something we did not ask for:
- [ ] What changed because of them:
