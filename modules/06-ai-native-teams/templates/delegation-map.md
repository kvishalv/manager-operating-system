# Delegation map: what to hand to agents

The limit on delegation is how fast and cheaply a person can check the result.

## Step 1 — Score each kind of work
| Kind of work | Easy to check? (tests, evals, diff) | Stakes if wrong (low/med/high) | Reversible? | Level |
|--------------|-------------------------------------|--------------------------------|-------------|-------|
| | | | | |
| | | | | |
| | | | | |

## Step 2 — Pick a level
| Level | Meaning | Usually fits |
|-------|---------|--------------|
| **4. Full hand-off** | Agent does it end to end; a person spot-checks a sample | Easy to check + low stakes + reversible |
| **3. Agent does, person reviews** | Every result reviewed before merge or action | Easy to check + medium stakes |
| **2. Person leads, agent assists** | Person decides the approach; agent drafts parts | Hard to check, or high stakes |
| **1. Person only** | No agent, on purpose | Learning reps, sensitive judgment, people decisions |

## Step 3 — Raise the level on purpose
To move work up one level, make it easier to check:
- Add tests or a fixed eval set:
- Write the spec or acceptance criteria first:
- Add a guardrail in code (not in the prompt):

## Review monthly
- Moved up:
- Moved down (and why):
