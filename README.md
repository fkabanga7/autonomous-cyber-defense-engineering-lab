# Autonomous Cyber Defense Engineering Lab (ACDRL)

**Research mission:** Autonomous Cyber Defense and Resilience Engineering for Critical Financial Infrastructure and Spacecraft Systems.

ACDRL is an independent applied research and engineering initiative investigating how AI-supported detection and adaptive defensive decisions can protect mission-critical systems while respecting safety, availability, and operational constraints.

## In brief
- ACDRL builds a **domain-independent, advisory-only cyber-defense core**: it observes events, assesses risk and recommends actions; a safety gate can veto any action and every decision is audited.
- The first testbed is **synthetic critical financial payment systems**; spacecraft and ground-segment systems are the second domain.
- Research hypotheses (temporal context, uncertainty, constrained decisions, transfer) are tested through preregistered, reproducible experiments.
- **Current status:** architecture documented (CORE-001); minimal core implemented and unit-tested (CORE-002, 11/11 tests; [evidence](evidence/CORE-002/)); temporal context (CORE-003) specified, not implemented. **No experimental results yet.**

```mermaid
flowchart LR
    A[Domain adapter<br/>native events] --> B[Ingestion<br/>validation]
    B --> C[Detection<br/>rules, later temporal]
    C --> D[Risk<br/>assessment]
    D --> E[Decision<br/>advisory only]
    E --> F{Safety gate<br/>veto}
    F --> G[Audit trail<br/>+ advisory output]
```

## Run the tests
```bash
PYTHONPATH=src python -m unittest discover -s tests -v
```
Requires Python 3.12 or later. Archived runs, environment note and SHA-256 hashes: [`evidence/CORE-002`](evidence/CORE-002/).

## Technical core: mathematics and artificial intelligence
Mathematics and AI come first in the research design; the cybersecurity domains are the settings in which they are validated. The table below is the **planned technical scope**: only the deterministic core (CORE-002) is implemented today, and none of these methods has yet been evaluated.

| Pillar | Sub-domains |
| --- | --- |
| Mathematics | Probability and Bayesian statistics; stochastic processes and time series; decision theory and constrained, multi-objective optimization; graph theory; game theory; Monte Carlo simulation |
| Artificial intelligence | Machine learning; deep learning (temporal convolutional and recurrent networks, transformers, autoencoders, graph neural networks); reinforcement learning (safe, constrained, offline); probabilistic models, conformal prediction and out-of-distribution detection; adversarial robustness |

Every method is compared with a simpler baseline in preregistered experiments, so that its contribution is demonstrated rather than assumed.

## Research sequence
The reusable, domain-independent defense core is the primary engineering product. Domains are validation environments, evaluated in this order:

1. **Critical financial payment systems (first testbed):** synthetic events and isolated simulations of authentication, transaction processing, communication and availability threats.
2. **Spacecraft and ground-segment systems (second domain):** independent evaluation of which methods transfer, which require adaptation, and which do not.

## Publication plan
Three focused articles rather than one monolithic document:

| Article | Hypotheses | Focus |
| --- | --- | --- |
| 1 | H1 | Temporal context versus stateless detection at a fixed false-alarm budget |
| 2 | H2, H3 | Uncertainty-aware and safety-constrained defensive decisions |
| 3 | H4 | Transfer of the framework to spacecraft systems |

## Research method
Problem → Literature → Research question → Hypothesis → Mathematical model → Simulation → Baselines → Experiment → Evaluation → Evidence → Publication or prototype.

Research claims must be supported by reproducible, preregistered experiments and a documented comparison to relevant prior work. This repository does not claim operational validation or novelty before evidence is available.

## Project management
- [Master research framework](docs/MASTER_FRAMEWORK.md)
- [Project charter](PROJECT_CHARTER.md)
- [Roadmap](ROADMAP.md)
- [Research log](RESEARCH_LOG.md)
- [Experiment registry](EXPERIMENT_REGISTRY.md)
- [Evidence register](EVIDENCE_REGISTER.md)

## Safety and data
Only authorized, isolated simulations and legally usable data are in scope. Never commit credentials, sensitive operational configurations, confidential financial records, or restricted spacecraft information. Do not target operational satellites, ground stations, or payment systems. The framework is advisory-only.

## Status
**Phase 0 — governance and alignment.** CORE-001 is documented, CORE-002 is implemented and locally unit-tested (11/11, [evidence](evidence/CORE-002/)), and CORE-003 is specified but not implemented. No experimental results have been reported yet.

## Language
This repository is maintained in English only.

## Reproducibility
Each experiment will record its ID, protocol, environment, code commit, dataset provenance, parameters and seeds (where applicable), baselines, metrics, results, and limitations.

## License and citation
Released under the [MIT License](LICENSE). Citation metadata will be added after review.
