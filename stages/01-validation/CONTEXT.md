# Stage 01: Validation

Find out whether a real problem exists, whether people already pay to work around it, and decide to build or kill.

## Inputs
| Source | File/Location | Section/Scope | Why |
|---|---|---|---|
| Product | `../../_config/product.md` | "Summary" | The idea being tested |
| Customer | `../../_config/icp.md` | Full file | Who to interview and what fit looks like |
| Guide | `references/interview-guide.md` | Full file | How to run and record interviews |

## Process
1. Write the riskiest assumption about the problem in one sentence.
2. Hold problem interviews using the guide. Record what each person said and did, not what they might do.
3. Score the evidence on the willingness-to-pay scorecard.
4. Apply the decision gate and write the decision with its reasons.
5. Update `output/STATUS.md`.

## Outputs
| Artifact | Location | Format |
|---|---|---|
| Interview notes | `output/interview-notes.md` | Markdown |
| Scorecard and decision | `output/validation-scorecard.md` | Markdown |
| Status | `output/STATUS.md` | Markdown |

## Audit
| Check | Pass condition |
|---|---|
| Evidence | Every score points to an interview note |
| Honesty | No interview, quote or payment is invented |
| Decision | The gate result is build or kill, with reasons |
