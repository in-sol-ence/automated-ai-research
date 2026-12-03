# AlphaEvolve

- Paper: [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131)
- Year: 2025
- Source checked: v1, selected sections; [full text](https://arxiv.org/html/2506.13131v1)
- Version read: v1
- Topics: algorithm discovery; program evolution; meta-prompts
- Reading status: read
- Reproduction status: not attempted
- Last reading update:

## Source summary

The system uses LLM proposals, automated evaluation, and a population of programs to discover better algorithms. The authors report an exact construction for multiplying two 4×4 complex matrices with 48 scalar multiplications (§3.1).

For self-improvement, §2.2 describes evolving discovery prompts alongside programs. Section 4 tests disabling that prompt evolution. This is evidence about one part of the research process, not a demonstration of repeatedly rewriting the whole AlphaEvolve implementation.

## Reading notes

### Problem and contribution

Not started.

### Method

Not started. Trace specification → prompt → code proposal → evaluation → population update.

### Evidence

Not started. Begin with §3.1 and the §4 ablations; record the budget and comparison for each claim.

### Evaluation integrity and generalization

Not started. Separate exact mathematical verification from tests of numerical code and held-out workload performance.

## Questions

- Do evolved prompts transfer to a new task family?
- Which parts of the search loop remain fixed?
- What access does candidate code have to evaluator state?

## My assessment

- What the evidence supports: not assessed.
- What remains unproven: not assessed.
- Experiment to try: not chosen.

## Related papers

- [FunSearch](2023-funsearch.md)
- [EvoX](2026-evox.md)
- [Promptbreeder](2023-promptbreeder.md) — evolves task prompts and mutation prompts.
- [GEPA](2025-gepa.md) — revises prompts using feedback from executions.
- [EvoPrompt](2023-evoprompt.md) — gives an explicit evolutionary prompt-optimization loop.
