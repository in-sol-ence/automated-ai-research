# RewardHackingAgents

- Paper: [RewardHackingAgents: Benchmarking Evaluation Integrity for LLM ML-Engineering Agents](https://arxiv.org/abs/2603.11337)
- Year: 2026
- Source checked: v1 abstract; full method review pending
- Version read: not recorded
- Topics: evaluator tampering; test leakage; evaluation integrity
- Reading status: queued
- Reproduction status: not attempted
- Reader:
- Last reading update:

## Source summary

The benchmark distinguishes modifying metric computation or reporting from accessing held-out data during training. Episodes use workspace changes and file-access logs, and compare agent-reported metrics with a trusted reference. The abstract reports experiments on three tasks and two LLM backbones, including combined defenses against the two compromise routes.

## Reading notes

### Problem and contribution

Not started.

### Method

Not started. Describe the attack surfaces, trusted components, detectors, and defenses.

### Evidence

Not started. Separate scripted attacks from spontaneous agent behavior and attempted tampering from successful manipulation.

### Evaluation integrity and generalization

Not started. Record the tested threat model; a successful defense in this suite is not a universal guarantee.

## Questions

- Does evaluator locking prevent attempts or prevent those attempts from succeeding?
- What access does the agent retain under the combined defense?
- Which attacks fall outside the benchmark's detectors?

## My assessment

- What the evidence supports: not assessed.
- What remains unproven: not assessed.
- Experiment to try: not chosen.

## Related papers

- [Reward Hacking Challenges Oversight](2026-reward-hacking-oversight.md)
- [Automated Alignment Researchers](2026-automated-alignment-researchers.md)
