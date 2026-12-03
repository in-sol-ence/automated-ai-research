# EvoPrompt

- Paper: [EvoPrompt: Connecting LLMs with Evolutionary Algorithms Yields Powerful Prompt Optimizers](https://arxiv.org/abs/2309.08532)
- Year: 2023
- Source checked: v3, §3 and appendix A; [full text](https://arxiv.org/html/2309.08532)
- Version read: v3, selected sections
- Topics: prompt optimization; genetic algorithms; differential evolution
- Reading status: queued
- Reproduction status: not attempted
- Reader:
- Last reading update:

## Source summary

EvoPrompt treats task prompts as a population. Algorithm 1 scores initial prompts on a development set, selects parent prompts, uses an LLM to generate new prompts through evolutionary operators, evaluates them, and updates the population. Sections 3.2 and 3.3 instantiate this loop with a genetic algorithm and differential evolution. The method evolves task prompts, while the operators that direct their evolution are configured by the researchers.

## Reading notes

### Problem and contribution

Not started. Focus on how the paper makes discrete prompt search an explicit evolutionary algorithm.

### Method

Not started. Trace initialization → parent selection → LLM mutation or crossover → evaluation → population update.

### Evidence

Not started. Check task-level results and compute budgets against the reported baselines.

### Evaluation integrity and generalization

Not started. Check the development-set selection process and held-out evaluation.

## Questions

- How do the genetic and differential-evolution variants differ in candidate selection?
- What happens when the population converges on similar prompts?

## My assessment

- What the evidence supports: not assessed.
- What remains unproven: not assessed.
- Experiment to try: not chosen.

## Related papers

- [AlphaEvolve](2025-alphaevolve.md)
- [Promptbreeder](2023-promptbreeder.md)
- [GEPA](2025-gepa.md)
