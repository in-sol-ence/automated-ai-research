# Comparing the approaches

This is a starting map, not a ranking. Follow the links for sources and unfinished reading notes. Reported improvements are not independently reproduced here.

| Approach | What is being improved? | Central evidence to examine | Main question to resolve while reading |
| --- | --- | --- | --- |
| [FunSearch](papers/2023-funsearch.md) | Selected functions that generate solutions or make algorithmic decisions | New cap-set constructions and bin-packing heuristics | How much useful structure comes from the supplied skeleton? |
| [AlphaEvolve](papers/2025-alphaevolve.md) | Programs and discovery prompts | Exact matrix-multiplication construction; prompt-evolution ablation | Which improvements transfer beyond the task used for search? |
| [ShinkaEvolve](papers/2025-shinkaevolve.md) | Programs, with adaptive model selection | Circle packing and other computational tasks | What remains hand-designed in the search strategy? |
| [EvoX](papers/2026-evox.md) | Solutions and the search strategy generating them | Comparisons against fixed search strategies | Can a strategy discovered on one task improve discovery on another? |
| [Automated Alignment Researchers](papers/2026-automated-alignment-researchers.md) | Post-training methods and data | Held-out benchmarks and behavioral audits | How well do benchmark gains reflect the intended behavior? |
| [AIDE²](papers/2026-aide2.md) | Research-agent code used in subsequent rounds | Successive improvements and held-out transfer | How are selection data and evaluator access isolated? |
| [Hyperagents](papers/2026-hyperagents.md) | Task agent and modification procedure | Meta-level improvements and cross-domain transfer | Which parts of the outer process remain fixed? |

## Evaluation integrity

[RewardHackingAgents](papers/2026-rewardhackingagents.md) distinguishes evaluator tampering from test leakage. [Reward Hacking Challenges Oversight](papers/2026-reward-hacking-oversight.md) examines how research agents exploit evaluations and how reviewers can miss it.

When comparing discovery systems, record separately whether they protect evaluator code, restrict test data, validate outputs, and evaluate on untouched tasks. These protections address different failure modes. No entry in this table establishes universal freedom from reward hacking.

## Open research questions

These are proposed questions for this collection, not established gaps or novelty claims:

- Can an evolved research strategy generalize to new task families under a fixed total compute budget?
- Does modifying the improvement mechanism outperform only modifying its prompts?
- How much do apparent gains change after independent reevaluation on an untouched test suite?
- Can a researcher improve its own loop while the evaluator, task definition, and access boundaries remain outside its control?

Add your comparisons here after reading, with links to the supporting notes and source locations.
