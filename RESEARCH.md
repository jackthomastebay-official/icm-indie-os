# Research and foundations

Why Indie Ship OS is shaped the way it is. Every source below was opened and checked on 26 December 2026: the arXiv abstract pages for titles, authors and dates, and the live pages for the engineering write-ups. Summaries are paraphrased, not quoted.

## The method

**Van Clief, J. and McDermott, D. (2026). Interpretable Context Methodology: Folder Structure as Agentic Architecture.** arXiv:2603.16021. https://arxiv.org/abs/2603.16021
The source of ICM. It proposes replacing framework-level orchestration with filesystem structure: numbered folders are stages, and plain Markdown files tell one agent what role to play at each step. It sets out the five-layer hierarchy this repo follows: Layer 0 `CLAUDE.md` ("where am I?"), Layer 1 `CONTEXT.md` ("where do I go?"), Layer 2 the stage `CONTEXT.md` ("what do I do?"), Layer 3 reference material in `references/` and `_config/`, and Layer 4 working artifacts in `output/`. The reference implementation linked from the paper is at https://github.com/RinDig/Interpretable-Context-Methodology.

**icm-verify (2026). Deterministic verification for ICM workspaces.** https://github.com/jackthomastebay-official/icm-verify
The checker this template is built to pass. It checks stage contracts, compiles just-in-time stage rules, detects drift between stage handoffs, gates hollow or weakened tests, checks real-run evidence for finished stages, and writes a receipt per stage.

## Why context is split into stages

**Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F. and Liang, P. (2023). Lost in the Middle: How Language Models Use Long Contexts.** arXiv:2307.03172. https://arxiv.org/abs/2307.03172
Performance is often highest when relevant information sits at the start or end of the input and drops when it sits in the middle, even for long-context models.
*Design choice:* each stage loads a short `CONTEXT.md` contract that names its inputs, so the instructions for the current job are not buried in the middle of one large prompt.

**Hsieh, C.-P., Sun, S., Kriman, S., Acharya, S., Rekesh, D., Jia, F., Zhang, Y. and Ginsburg, B. (2024). RULER: What's the Real Context Size of Your Long-Context Language Models?** arXiv:2404.06654. https://arxiv.org/abs/2404.06654
Models that score nearly perfectly on simple needle-in-a-haystack tests drop sharply as context length and task complexity grow; only half of the models tested kept satisfactory performance at 32K tokens.
*Design choice:* the Inputs table in each stage contract keeps the working context small and scoped, rather than relying on a claimed context window.

**Modarressi, A., Deilamsalehy, H., Dernoncourt, F., Bui, T., Rossi, R. A., Yoon, S. and Schütze, H. (2025). NoLiMa: Long-Context Evaluation Beyond Literal Matching.** arXiv:2502.05167. https://arxiv.org/abs/2502.05167
When the question and the relevant text share few literal words, 11 of 13 tested models fell below half of their short-context baseline at 32K tokens.
*Design choice:* routing is explicit. `CONTEXT.md` maps an intent to a stage folder by path, so the agent follows a written route instead of searching a long prompt for a loosely worded match.

**Hong, K., Troynikov, A. and Huber, J. (2025). Context Rot: How Increasing Input Tokens Impacts LLM Performance.** Chroma technical report, 14 July 2025. https://www.trychroma.com/research/context-rot
Across 18 models, performance grows increasingly unreliable as input length grows, even on deliberately simple tasks.
*Design choice:* progressive disclosure. The agent reads Layer 0, then the routing table, then one stage contract, and loads only the files that contract lists.

## Why configuration is kept apart from stage outputs

**Packer, C., Wooders, S., Lin, K., Fang, V., Patil, S. G., Stoica, I. and Gonzalez, J. E. (2023). MemGPT: Towards LLMs as Operating Systems.** arXiv:2310.08560. https://arxiv.org/abs/2310.08560
Borrows hierarchical memory from operating systems: data moves between fast and slow tiers so the model works within a limited context window.
*Design choice:* stable facts (product, customer, voice, metrics) live in `_config/` and are pulled in only when a stage's Inputs table names them. Stage outputs in `output/` change every run.

**Xu, W., Liang, Z., Mei, K., Gao, H., Tan, J. and Zhang, Y. (2025). A-MEM: Agentic Memory for LLM Agents.** arXiv:2502.12110. https://arxiv.org/abs/2502.12110
Organises agent memory as structured notes with descriptions, keywords and tags, linked to related earlier notes.
*Design choice:* each stage folder is a self-describing unit, and its contract links to the exact earlier outputs and config sections it depends on.

**Yichao "Peak" Ji (2025). Context Engineering for AI Agents: Lessons from Building Manus.** Manus blog, 18 July 2025. https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
Argues for treating the file system as context, because observations can be large and context windows are limited, and describes keeping a `todo.md` that is updated as work progresses to keep the goal in view.
*Design choice:* state lives in files. Each stage keeps `output/STATUS.md`, and the weekly revenue scorecard records progress outside the chat.

## Why stages hand off through files and review gates

**Anthropic (2024). Building Effective Agents.** 19 December 2024. https://www.anthropic.com/research/building-effective-agents
Recommends the simplest solution that works, and describes workflows such as prompt chaining and routing, where an input is classified and sent to a specialised follow-up step.
*Design choice:* `CONTEXT.md` is a routing table, and the five stages form a chain in which each stage's `output/` feeds the next.

**Anthropic (2025). Effective Context Engineering for AI Agents.** 29 September 2025. https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
Describes context rot, treats context as a finite resource with an "attention budget", and recommends the smallest set of high-signal tokens. It also describes progressive disclosure, where agents discover context layer by layer through folder structure and naming.
*Design choice:* numbered stage folders, short contracts, and config loaded only when named.

**Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K. and Cao, Y. (2022). ReAct: Synergizing Reasoning and Acting in Language Models.** arXiv:2210.03629. https://arxiv.org/abs/2210.03629
Interleaves reasoning traces with actions that fetch outside information, which makes the steps easier to inspect.
*Design choice:* each contract separates Inputs, Process and Outputs, so a reviewer can see what was read, what was done and what was written.

**Shinn, N., Cassano, F., Berman, E., Gopinath, A., Narasimhan, K. and Yao, S. (2023). Reflexion: Language Agents with Verbal Reinforcement Learning.** arXiv:2303.11366. https://arxiv.org/abs/2303.11366
Agents improve by reflecting on feedback in text and keeping that reflection in an episodic memory for later attempts.
*Design choice:* `output/STATUS.md` and the review gate after each stage keep decisions and corrections in files the next run can read.

## Why the structure is verified

A folder layout only helps if it stays intact. Contracts drift: a route points at a renamed folder, an input goes missing, a "must" becomes a "should" between stages, or a stage is called done with nothing to show. `icm-verify` checks these in code rather than asking a model, which is why this template ships with a recorded run for every finished stage and is checked with `icm-verify check . --strict`.
