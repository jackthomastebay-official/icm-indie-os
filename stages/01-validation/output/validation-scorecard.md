# Validation scorecard and decision

> [EXAMPLE — REPLACE WITH YOUR PRODUCT]

## Willingness-to-pay scorecard

| Signal | Interviews showing it | Score |
|---|---|---|
| Recent, specific incident | A, B, C | Strong |
| Workaround built or bought | B, C | Strong |
| Pays for developer tools today | A, B, C | Strong |
| Can change a webhook URL alone | A, B, C, E | Strong |
| Problem rarely happens | D, E | Weak for those interviews |

## Decision gate

| Gate question | Answer |
|---|---|
| Did most interviews describe a recent incident? | Yes, interviews A, B and C |
| Do people already spend time or money on it? | Yes, interviews B and C |
| Is there a narrow first version? | Yes, webhook delivery logs |

## Decision

Build. The first version records webhook deliveries, retries and response codes in one timeline. Uptime checks wait until customers ask for them.

## Handed to positioning

The buyer is a solo developer who has lost an evening tracing a missing webhook. The wedge is a single timeline of deliveries and retries.
