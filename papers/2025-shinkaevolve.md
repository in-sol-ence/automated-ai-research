# ShinkaEvolve

- Paper: [ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution](https://arxiv.org/abs/2509.19349)
- Year: 2025
- Source checked: v1 abstract and selected method sections; [full text](https://arxiv.org/html/2509.19349v1)
- Version read: not recorded
- Topics: program evolution; sample efficiency; novelty filtering
- Reading status: queued
- Reproduction status: not attempted
- Reader:
- Last reading update:

## Source summary

ShinkaEvolve combines parent sampling, code-novelty rejection sampling, and bandit-based LLM selection. The authors report a new best-known circle-packing result using 150 samples and experiments involving reasoning scaffolds, competitive programming, and mixture-of-experts losses. Section 3.2 describes enforcing immutable code blocks during rewrites.

## Reading notes

### Problem and contribution

Not started.

### Method

Not started. Track parent selection, novelty assessment, mutation, evaluation, and LLM selection.

### Evidence

Not started. Compare sample count, token cost, execution cost, and final solution quality separately.

### Evaluation integrity and generalization

Not started. A novelty filter and immutable blocks alone do not establish that candidate execution cannot exploit evaluation.

## Questions

- Which search parameters remain manually configured?
- Does novelty filtering improve final performance at the same total cost?
- How are circle-packing feasibility constraints checked?

## My assessment

- What the evidence supports: not assessed.
- What remains unproven: not assessed.
- Experiment to try: not chosen.

## Related papers

- [AlphaEvolve](2025-alphaevolve.md)
- [EvoX](2026-evox.md)
