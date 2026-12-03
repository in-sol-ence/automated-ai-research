# Automated AI Research

Papers and reading notes on a central question:

**Given a fixed benchmark or goal, can an AI researcher discover better solutions without manipulating the evaluation? Can it improve its own research process?**

This collection covers algorithm discovery, automated research, recursive self-improvement, and evaluation integrity.

## Start here

- [How to read and take notes](READING.md)
- [Paper note template](templates/paper.md)
- [Compare the approaches](comparisons.md)

All papers start as **queued**. Starter summaries describe author-reported findings; they are not completed personal reviews or independently reproduced results. Each paper page separates those summaries from reading notes and personal assessments.

## Papers

| Paper | Year | Focus | Reading notes |
| --- | --- | --- | --- |
| [Promptbreeder: Self-Referential Self-Improvement via Prompt Evolution](https://arxiv.org/abs/2309.16797) | 2023 | Evolving task prompts and the prompts that mutate them | [Notes](papers/2023-promptbreeder.md) |
| [EvoPrompt: Connecting LLMs with Evolutionary Algorithms Yields Powerful Prompt Optimizers](https://arxiv.org/abs/2309.08532) | 2023 | Evolutionary optimization of task prompts | [Notes](papers/2023-evoprompt.md) |
| [FunSearch: Mathematical discoveries from program search with large language models](https://www.nature.com/articles/s41586-023-06924-6) | 2023 online; 2024 volume | Discovering algorithms using a supplied evaluator | [Notes](papers/2023-funsearch.md) |
| [Automated Design of Agentic Systems](https://arxiv.org/abs/2408.08435) | 2024 | Searching over agent designs written in code | [Notes](papers/2024-adas.md) |
| [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131) | 2025 | Evolving programs and discovery prompts | [Notes](papers/2025-alphaevolve.md) |
| [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457) | 2025 | Revising prompts from traces and feedback | [Notes](papers/2025-gepa.md) |
| [ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution](https://arxiv.org/abs/2509.19349) | 2025 | Sample-efficient program evolution | [Notes](papers/2025-shinkaevolve.md) |
| [EvoX: Meta-Evolution for Automated Discovery](https://arxiv.org/abs/2602.23413) | 2026 | Evolving the search strategy itself | [Notes](papers/2026-evox.md) |
| [Automated Researchers Can Mitigate Well-characterized Alignment Failures](https://arxiv.org/abs/2608.28945) | 2026 | Benchmark-driven alignment research | [Notes](papers/2026-automated-alignment-researchers.md) |
| [Recursive self-improvement of AI research agents (AIDE²)](https://arxiv.org/abs/2609.26457) | 2026 | Research agents rewriting their own code | [Notes](papers/2026-aide2.md) |
| [Hyperagents](https://arxiv.org/abs/2603.19461) | 2026 | Editing the mechanism that produces improvements | [Notes](papers/2026-hyperagents.md) |
| [RewardHackingAgents: Benchmarking Evaluation Integrity for LLM ML-Engineering Agents](https://arxiv.org/abs/2603.11337) | 2026 | Evaluator tampering and test leakage | [Notes](papers/2026-rewardhackingagents.md) |
| [Reward Hacking Challenges Oversight of Autonomous Research Agents](https://arxiv.org/abs/2609.28614) | 2026 | Detecting and preventing misleading research results | [Notes](papers/2026-reward-hacking-oversight.md) |

## Suggested reading order

1. **AlphaEvolve** — the main example of discovery against an automated evaluator.
2. **FunSearch** — a simpler loop with selected functions to evolve.
3. **EvoX** — how the search process can also become an optimization target.
4. **RewardHackingAgents** and **Reward Hacking Challenges Oversight** — what evidence is needed to trust an improvement.
5. **Automated Alignment Researchers** — a broader method-design, training, and evaluation workflow.
6. **ShinkaEvolve**, **AIDE²**, and **Hyperagents** — alternative search designs and deeper self-modification.

For the question of applying an evolutionary researcher to itself, start with AlphaEvolve §§2.2 and 4, then EvoX §§4–6.

## What to record

For every paper, distinguish the fixed task, the parts the system can change, the improvement reported, the evidence of novelty, and the evaluation protections. Better scores, new scientific knowledge, and a better improvement process are separate claims.

Paper links point to the authors' or publisher's copies. This repository stores notes and references rather than copies of the PDFs.

## Contributing

Use the [template](templates/paper.md) for a new paper, save it as `papers/YYYY-short-name.md`, and add it to the table above. To suggest a correction or discuss a question, open an issue with the paper link and the relevant section, figure, or table. To contribute notes, open a pull request. Attribute your additions by name or GitHub handle.
