# FunSearch

- Paper: [Mathematical discoveries from program search with large language models](https://www.nature.com/articles/s41586-023-06924-6)
- Year: published online December 2023; Nature volume 625, 2024
- Source checked: abstract and selected method sections
- Version read: not recorded
- Topics: algorithm discovery; evolutionary search; mathematical constructions
- Reading status: queued
- Reproduction status: not attempted
- Reader:
- Last reading update:

## Source summary

FunSearch combines a frozen LLM with an evaluator and a database of programs. It evolves selected functions within a supplied skeleton. The authors report cap-set constructions beyond previously known bounds and bin-packing heuristics that improve on traditional baselines. See the FunSearch, Specification, and Evaluation sections.

## Reading notes

### Problem and contribution

Not started.

### Method

Not started. Identify the supplied skeleton, editable function, evaluator, and population selection.

### Evidence

Not started. Separate a new verifiable construction from average performance on sampled problem instances.

### Evaluation integrity and generalization

Not started. Record how invalid outputs are rejected and how the bin-packing search and test instances differ.

## Questions

- How much domain knowledge is encoded in the initial skeleton?
- What is the sampling cost of the reported discoveries?
- Which outputs can be verified independently of the search machinery?

## My assessment

- What the evidence supports: not assessed.
- What remains unproven: not assessed.
- Experiment to try: not chosen.

## Related papers

- [AlphaEvolve](2025-alphaevolve.md)
- [ShinkaEvolve](2025-shinkaevolve.md)
