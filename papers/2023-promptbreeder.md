# Promptbreeder

- Paper: [Promptbreeder: Self-Referential Self-Improvement via Prompt Evolution](https://arxiv.org/abs/2309.16797)
- Year: 2023
- Source checked: v1, §3 and selected appendices; [full text](https://arxiv.org/html/2309.16797)
- Version read: v1, selected sections
- Topics: prompt evolution; mutation prompts; self-referential search
- Reading status: queued
- Reproduction status: not attempted
- Reader:
- Last reading update:

## Source summary

Promptbreeder evolves task prompts alongside the mutation prompts used to generate new task prompts. Section 3 describes LLM-generated mutations, fitness measured on sampled question-and-answer pairs, and binary tournament selection. Section 3.2.3 describes changing the mutation prompts themselves through hypermutation. The appendices include examples of mutation prompts and an evolutionary run.

## Reading notes

### Problem and contribution

Not started. Focus on how evolving the instructions for prompt mutation differs from evolving task prompts alone.

### Method

Not started. Trace task prompt → mutation prompt → candidate prompt → evaluation → selection, then the hypermutation step.

### Evidence

Not started. Check the ablations for the contribution of mutation-prompt evolution.

### Evaluation integrity and generalization

Not started. Check how training examples are sampled and which tasks are held out.

## Questions

- How is the effect of a changed mutation prompt attributed to downstream task-prompt quality?
- Which parts of the prompt-mutation procedure remain fixed?

## My assessment

- What the evidence supports: not assessed.
- What remains unproven: not assessed.
- Experiment to try: not chosen.

## Related papers

- [AlphaEvolve](2025-alphaevolve.md)
- [GEPA](2025-gepa.md)
- [EvoPrompt](2023-evoprompt.md)
