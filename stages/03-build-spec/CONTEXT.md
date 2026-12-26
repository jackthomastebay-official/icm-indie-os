# Stage 03: Build spec

Write the lean MVP scope, the non-goals, the acceptance criteria and the ship checklist.

## Inputs
| Source | File/Location | Section/Scope | Why |
|---|---|---|---|
| Previous stage | `../02-positioning/output/positioning.md` | "From validation" | The scope decided in validation |
| Previous stage | `../02-positioning/output/positioning.md` | "Pricing hypothesis" | Limits the free tier depends on |
| Product | `../../_config/product.md` | "Decisions already made" | Decisions the spec follows |
| Guide | `references/mvp-scope-guide.md` | Full file | How to cut scope |

## Process
1. List the smallest set of features that delivers the positioned promise.
2. Write the non-goals, including anything postponed in validation.
3. Write acceptance criteria a person can check by using the product.
4. Write the ship checklist.
5. Update `output/STATUS.md`.

## Outputs
| Artifact | Location | Format |
|---|---|---|
| Build spec | `output/build-spec.md` | Markdown |
| Status | `output/STATUS.md` | Markdown |

## Audit
| Check | Pass condition |
|---|---|
| Scope | Every feature traces to the positioned promise |
| Non-goals | Postponed work from validation is listed as a non-goal |
| Acceptance | Each criterion can be checked by using the product |
