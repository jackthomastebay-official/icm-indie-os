# Indie Ship OS workspace

You are in **Indie Ship OS** (`icm-indie-os`), a layered ICM (Interpretable Context Methodology) workspace for one person shipping a product: validate the problem, position it, spec the build, launch it, then run outreach.

## How to work here

1. Read this file (Layer 0), then `CONTEXT.md` (Layer 1) to find your stage.
2. Open that stage's `CONTEXT.md` (Layer 2). It lists exactly which files to load.
3. Load only those files. Never load the whole workspace.
4. Write results to the stage's `output/` and update `output/STATUS.md`.
5. Stop at the stage's review gate and let the founder read the output before the next stage starts.

## Folder map

```
icm-indie-os/
  AGENTS.md, CLAUDE.md   Layer 0: where am I (identical; AGENTS.md is a regular file)
  CONTEXT.md             Layer 1: where do I go (routing table)
  _config/               Layer 3: product, customer, voice and metrics (shared by every stage)
  stages/
    01-validation/  02-positioning/  03-build-spec/  04-launch-kit/  05-outreach-ops/
      CONTEXT.md         Layer 2: stage contract (Inputs, Process, Outputs, Audit)
      references/        Layer 3: rules and templates for this stage
      output/            Layer 4: STATUS.md, artifacts, evidence/
  RESEARCH.md            why the workspace is shaped this way
```

## Rules that apply to every stage

- Load only the files named in the stage's Inputs table.
- Write every artifact inside the stage's `output/` folder.
- Carry figures, prices and decisions forward exactly as the previous stage wrote them, or record the change and its reason in `output/STATUS.md`.
- Label every claim as evidence (someone said or did it) or assumption (we think it).
- Never invent interviews, quotes, customers, metrics or revenue.
- Never send outreach, publish a post or charge a card. Draft it and leave the send to the founder.
- Record a real run for each finished stage in `output/evidence/`, then run `icm-verify check . --strict`.
