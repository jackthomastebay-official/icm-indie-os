# Indie Ship OS: task routing (Layer 1)

Match the request to one stage, then open that stage's `CONTEXT.md`. Load only what that stage lists.

| If the request is about... | Go to | Hands off to |
|---|---|---|
| Problem interviews, willingness to pay, kill or build decision | `stages/01-validation/CONTEXT.md` | 02-positioning, or stop if the decision is kill |
| Landing page angle, competitive wedge, pricing hypothesis | `stages/02-positioning/CONTEXT.md` | 03-build-spec |
| MVP scope, non-goals, acceptance criteria, ship checklist | `stages/03-build-spec/CONTEXT.md` | 04-launch-kit |
| Launch post, Show HN, X and Indie Hackers drafts, changelog, demo script | `stages/04-launch-kit/CONTEXT.md` | 05-outreach-ops |
| Cold outreach drafts, follow-up cadence, weekly revenue scorecard | `stages/05-outreach-ops/CONTEXT.md` | back to 01-validation when replies change the problem |

## Shared configuration (Layer 3)

| File | Holds |
|---|---|
| `_config/product.md` | What the product is, its stage, and the decisions already made |
| `_config/icp.md` | Who buys, the job they hire it for, and where they gather |
| `_config/voice.md` | How the founder writes, with words to use and avoid |
| `_config/metrics.md` | The revenue goal and the weekly numbers that track it |

## Background

`RESEARCH.md` maps each design choice in this workspace to the paper or engineering write-up behind it.
