# Indie Ship OS

> **Try it first:** score this workspace or any public GitHub repo in your browser with the free 10-second [ICM Context Checker](https://icm-context-checker.vercel.app), built by [@jvcktebvy](https://x.com/jvcktebvy).

**A layered ICM workspace for AI builders, indie hackers and solopreneurs.**

`icm-indie-os` is a forkable operating system for one person taking a product from "is this a real problem?" to paying customers. It uses Interpretable Context Methodology (ICM): the work is split into five numbered stage folders, and plain Markdown files tell your AI agent where it is, which stage to run, and exactly which files to read.

The five stages:

1. **`stages/01-validation/`**: problem interviews, a willingness-to-pay scorecard, and a build or kill decision.
2. **`stages/02-positioning/`**: landing page angle, competitive wedge, pricing hypothesis.
3. **`stages/03-build-spec/`**: lean MVP scope, non-goals, acceptance criteria, ship checklist.
4. **`stages/04-launch-kit/`**: launch post, Show HN, X and Indie Hackers drafts, changelog, demo script.
5. **`stages/05-outreach-ops/`**: cold outreach drafts, follow-up cadence, weekly revenue scorecard.

Every stage ships with a filled-in example for a fictional product, PingLedger, marked `[EXAMPLE — REPLACE WITH YOUR PRODUCT]`, so you can see how each stage's `output/` feeds the next.

## Why layered ICM beats one big prompt or a pile of skills

| | Monolithic system prompt | Unstructured skills folder | Layered ICM + `icm-verify` |
|---|---|---|---|
| What the agent loads | Everything, every time | Whichever skill files it decides to open | Layer 0, the routing table, one stage contract, and only the files that contract lists |
| Token budget | Grows with every rule you add | Grows as skills pile up and overlap | Stays tied to the active stage |
| Context rot | Rules sink into the middle of a long prompt | Depends on the agent picking the right file | The stage contract puts the current job's inputs and steps up front |
| Routing | Implicit, inside prose | Implicit, by file name or description match | An explicit table from intent to one stage folder |
| Handoffs | Live in the chat history | Live in the chat history | Written to `output/` files a human can read and edit between stages |
| Portability | Often tied to one tool's format | Varies by tool | Plain Markdown and folders, readable by any agent or editor |
| Checking | Read it and hope | Read it and hope | `icm-verify` checks contracts, routes, handoffs and evidence in code |

## What `icm-verify` is for

[`icm-verify`](https://github.com/jackthomastebay-official/icm-verify) is a checker for ICM workspaces, in the way a linter or compiler checks code. It reads the files directly and never asks a model whether a stage is done. It catches:

- **Broken routes:** the root `CONTEXT.md` points at a stage `CONTEXT.md` that does not exist.
- **Missing or incomplete contracts:** a stage with no `CONTEXT.md`, or without its `Inputs`, `Process` or `Outputs` sections.
- **Missing or empty inputs and outputs:** a declared file that is absent or blank, or a named section that is not in the input file.
- **Outputs written outside the stage:** a declared output that is not under the stage's `output/` folder.
- **Handoff drift:** a duty weakened ("must" to "should"), a flipped negation, an open question marked decided without a recorded decision, a dropped constraint, a changed number, a dropped or altered citation, or a quote that is not in its source.
- **Weakened tests:** deleted, skipped or loosened tests, tests with no real assertions, and mock-only tests.
- **Done without proof:** a finished stage with no real-run evidence, a recorded run that failed, or an output that changed after its evidence was recorded.

It also compiles a short rule block for a stage with `icm-verify prompt <stage>`, to re-read before the stage runs and after compaction, and writes a receipt for each stage.

This template passes `icm-verify check . --strict`, which treats warnings as failures, with no findings:

```
$ node /path/to/icm-verify/bin/icm-verify.mjs check . --strict
icm-verify 0.1.0: 5 stages in /workspace/personal-brand/icm-indie-os
result: pass
```

## 60-second quickstart

```sh
# 1. Get the template
git clone https://github.com/jackthomastebay-official/icm-indie-os.git
cd icm-indie-os

# 2. Get the checker (needs Node 22 or later)
git clone https://github.com/jackthomastebay-official/icm-verify.git ../icm-verify
cd ../icm-verify && npm install && npm run build && cd -

# 3. Replace the PingLedger example with your product
#    _config/product.md, _config/icp.md, _config/voice.md, _config/metrics.md

# 4. Check the workspace
node ../icm-verify/bin/icm-verify.mjs check . --strict

# 5. Open your agent in this folder and start Stage 01
#    "Read CLAUDE.md, then CONTEXT.md, then run stages/01-validation."
```

When you replace an example output, record your own run in that stage's `output/evidence/run.json` (see the existing files for the format), because the recorded `outputSha256` changes with the file.

## Architecture map

```
icm-indie-os/
  CLAUDE.md, AGENTS.md   Layer 0  where am I? Identity and rules for every stage
  CONTEXT.md             Layer 1  where do I go? Intent -> stage routing table
  _config/               Layer 3  product, customer, voice, metrics (stable across runs)
    product.md  icp.md  voice.md  metrics.md
  stages/
    01-validation/
    02-positioning/
    03-build-spec/
    04-launch-kit/
    05-outreach-ops/
      CONTEXT.md         Layer 2  what do I do? Inputs, Process, Outputs, Audit
      references/        Layer 3  guides and rules for this stage
      output/            Layer 4  STATUS.md, artifacts, evidence/run.json
  RESEARCH.md            the papers and write-ups behind the design
```

`icm-verify` sits outside the workspace and checks it. The layer names follow the ICM paper (arXiv:2603.16021).

## Research and foundations

Full notes are in [`RESEARCH.md`](RESEARCH.md).

| Source | Supports |
|---|---|
| [Interpretable Context Methodology: Folder Structure as Agentic Architecture](https://arxiv.org/abs/2603.16021) (arXiv:2603.16021) | The five-layer folder structure itself |
| [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) (arXiv:2307.03172) | Short stage contracts instead of one long prompt |
| [RULER: What's the Real Context Size of Your Long-Context Language Models?](https://arxiv.org/abs/2404.06654) (arXiv:2404.06654) | Scoping each stage's inputs |
| [NoLiMa: Long-Context Evaluation Beyond Literal Matching](https://arxiv.org/abs/2502.05167) (arXiv:2502.05167) | Explicit routing by path |
| [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.trychroma.com/research/context-rot) (Chroma, 2025) | Progressive disclosure, one stage at a time |
| [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) (arXiv:2310.08560) | Keeping `_config/` apart from stage outputs |
| [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110) (arXiv:2502.12110) | Self-describing stages linked to their inputs |
| [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) (Manus, 2025) | Files as context; `STATUS.md` as progress record |
| [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (Anthropic, 2024) | Routing and chained stages |
| [Effective Context Engineering for AI Agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) (Anthropic, 2025) | Small, high-signal context per stage |
| [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) (arXiv:2210.03629) | Contracts that separate inputs, process and outputs |
| [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) (arXiv:2303.11366) | Review gates and status notes between stages |

## Author

Built by [Jack Tebay](https://jackthomastebay.co.uk/). MIT licensed.
