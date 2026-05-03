# AISA: AI Safety Architecture

AISA is a constraint-first runtime architecture for governing AI decision execution.

The core idea is simple: AI model outputs should be treated as structured proposals, not final decisions. Before a model output is allowed to affect a downstream system, it should pass through a deterministic policy layer that returns one of three verdicts:

- `COMMIT`: the proposal satisfies the policy and can proceed.
- `REJECT`: the proposal violates policy and is blocked.
- `CORRECT`: the proposal is rewritten into a safer fallback output.

This repository currently hosts an interactive companion artifact for a CAP 4630 Artificial Intelligence research project on deterministic runtime governance for AI decision pipelines. The research efforts repo development are ongoing.

## Interactive Artifact

The interactive artifact visualizes:

- the AISA runtime decision flow,
- the Constraint Specification Language evaluator,
- the Decision Transaction Model,
- the COMMIT / REJECT / CORRECT verdict paths,
- audit traces,
- and empirical findings comparing deterministic enforcement with prompt-based policy enforcement.

## Research Context

This work investigates whether deterministic constraint enforcement can provide more reproducible and auditable policy compliance than prompt-based policy enforcement by frontier language models.

The project evaluates AISA on CIFAR-10-derived structured proposals and studies coverage-risk behavior, correction behavior, runtime latency, and compositional policy compliance.

## Status

Research prototype. Not production-ready.

## Author

David Schallipp  
Florida Atlantic University  
CAP 4630: Artificial Intelligence
