# ACDRL — Master Research and Engineering Framework

**Version:** 1.2 (English repository edition) | **Date:** 2026-12-02  
**Status:** Scientific direction and abstract approved. Chapter structure proposed. No chapters of the master document are drafted in this repository. The master document is drafted in French and translated to English for this repository.

## Research identity

| Item | Statement |
| --- | --- |
| Central focus | Autonomous cyber-defense decision-making under uncertainty and operational constraints |
| System type | Integrated detection, AI-supported decision-making, and independent safety enforcement |
| Primary validation domain | Critical financial payment systems |
| Second validation domain | Spacecraft and ground-segment systems |
| Method | Mathematical modeling, reproducible simulation, cybersecurity engineering, and evidence-gated evaluation |
| Engineering maturity | CORE-001 documented; CORE-002 implemented and locally unit-tested (11/11); CORE-003 specified, not implemented |

## Approved abstract
Critical financial systems operate in environments where cyber threats, incomplete information, and strict availability requirements make defensive decision-making particularly challenging. Although cybersecurity monitoring can identify suspicious activities, detecting a potential threat does not necessarily determine the most appropriate response. An excessive defensive intervention may disrupt legitimate operations, while an insufficient response may allow a threat to escalate. The fundamental challenge is therefore to select effective defensive actions under uncertainty while preserving operational safety and continuity.

The Autonomous Cyber Defense Engineering Lab (ACDRL) investigates the design and experimental validation of an integrated cyber-defense framework combining security monitoring, contextual threat detection, uncertainty assessment, intelligent decision-making, and independent safety enforcement. Its primary objective is to develop and evaluate methods for selecting defensive responses that balance cybersecurity effectiveness, operational consequences, and explicitly defined safety constraints.

The framework adopts a modular architecture in which observations are processed through detection, risk assessment, candidate decision generation, safety evaluation, and audit mechanisms. Mathematical modeling provides the foundation for representing system conditions, uncertainty, response costs, and operational constraints. Mathematics and artificial intelligence form the technical core of the framework: probability and statistics, stochastic processes and time series, optimization and decision theory, graph theory, game theory, Monte Carlo simulation, machine learning, deep learning and reinforcement learning. Each method is compared with a simpler baseline so that its measurable advantage is demonstrated rather than assumed.

The research begins with critical financial payment systems, using synthetic events and isolated simulations to examine threats affecting authentication, transaction processing, service availability, and supporting infrastructure. A subsequent research stage will investigate whether the developed methods can be adapted to spacecraft and ground-segment systems without compromising domain-specific safety requirements.

The engineering methodology follows an evidence-driven progression from deterministic prototypes to temporal detection, uncertainty-aware analysis, constrained decision optimization, and controlled experimental evaluation. Each stage requires reproducible tests, baseline comparisons, documented limitations, and explicit verification of safety properties before advancing.

At the current stage, ACDRL has documented its initial modular architecture and implemented a deterministic, advisory-only Python prototype. Eleven unit tests have passed, providing preliminary evidence of correct behavior for selected ingestion, detection, decision, and safety functions. These results do not yet establish autonomous operational capability or real-world cybersecurity effectiveness.

The expected contribution is an experimentally evaluated approach to cyber-defense decision-making in which uncertainty, operational constraints, and independent safety controls are incorporated into the selection and assessment of defensive responses. The research aims to determine when increasingly autonomous methods offer measurable benefits over conventional advisory approaches, and under which conditions human intervention remains necessary.

**Keywords:** Autonomous Cyber Defense; Critical Financial Systems; Decision-Making Under Uncertainty; Cyber Resilience; Safety-Constrained Optimization; Contextual Threat Detection; Artificial Intelligence; Payment Systems; Spacecraft Cybersecurity.

## Central research problem
How can an autonomous cyber-defense system select effective defensive actions under uncertainty while respecting operational constraints and preserving the resilience of critical systems, evaluated first in financial payment systems?

## Research principles
1. Attack the concrete engineering problem rather than adding unnecessary theory.
2. Place mathematics and AI at the technical core, and tie every method to a testable mechanism and a simpler baseline.
3. Treat detection, uncertainty, recommendation, permission, and execution as distinct functions.
4. Validate first in financial systems; evaluate spacecraft transfer separately and last.
5. Maintain independent safety enforcement and human authorization for consequential actions.
6. Make no scientific performance claims before reproducible, preregistered experiments.

## System progression

| Level | Capability | Status |
| --- | --- | --- |
| 1 | Deterministic advisory detection and safety checks (CORE-002) | Implemented, unit-tested |
| 2 | Bounded temporal context and configurable detection (CORE-003) | Specified |
| 3 | Explicit uncertainty, missingness, and abstention (CORE-004) | Planned |
| 4 | Safe multi-objective defensive decision selection (CORE-005) | Planned |
| 5 | Controlled comparative simulation and validation (CORE-006 and domain testbeds) | Planned |

## Publication plan
Article 1 tests H1 (temporal context versus stateless detection). Article 2 tests H2 and H3 (uncertainty-aware and safety-constrained decisions). Article 3 reports the spacecraft transfer evaluation (H4).

## Table of contents (validated plan, v2.2)

### General Introduction (domain-neutral)
0.1 Context · 0.2 Why detection alone is insufficient · 0.3 Decisions under uncertainty and constraints · 0.4 Central question and hypotheses · 0.5 Objectives and expected contributions · 0.6 Methodology and evidence requirements · 0.7 Scope, limitations and organization

### Part I — Foundations (mathematics and AI first)
- **Chapter 1.** Mathematical Foundations of Cyber-Defense Decisions: probability and statistics, stochastic processes, optimization, graphs, game theory; states, observations, actions; belief update; admissible action sets; loss and decision; testable hypotheses.
- **Chapter 2.** Artificial Intelligence and Computational Toolbox: time series, graph methods, uncertainty and calibration, machine and deep learning, decision and optimization, reinforcement learning, Monte Carlo, adversarial robustness, out-of-distribution detection.
- **Chapter 3.** Cyber Threats, Resilience of Critical Systems and Decision Challenges (domain-neutral): functional requirements and problem statement.
- **Chapter 4.** Existing Cyber-Defense Approaches and Research Gaps: literature matrix and positioning.

### Part II — System Architecture and Engineering
- **Chapter 5.** Modular Architecture and Engineering Contracts (CORE-001).
- **Chapter 6.** Deterministic Reference Model (CORE-002).
- **Chapter 7.** Temporal Context and Threat Detection (CORE-003).
- **Chapter 8.** Uncertainty-Aware and Safety-Constrained Decision-Making (CORE-004 and CORE-005).

### Part III — Simulation and Experimental Validation
- **Chapter 9.** Financial Payment System Modeling and Simulation, first testbed (ACDRL-FIN-001).
- **Chapter 10.** Experimental Design, Baselines and Metrics.
- **Chapter 11.** Experimental Results and Comparative Analysis (written only after the experiments).

### Part IV — Cross-Domain Validation and Synthesis
- **Chapter 12.** Transfer Evaluation to Spacecraft Systems.
- **Chapter 13.** Contributions, Limitations and Perspectives.

**Appendices:** references; glossary; mathematical notation; versioned interface contracts; algorithms; scenario configurations; test reports; experiment registry; evidence register; reproducibility instructions.

## Engineering-to-chapter alignment

| Engineering item | Chapter | Status |
| --- | --- | --- |
| Mathematical model and AI toolbox | 1–2 | Drafted in the master document |
| CORE-001 | 5 | Documented |
| CORE-002 | 6 | Implemented, unit-tested |
| CORE-003 | 7 | Specified |
| CORE-004 / CORE-005 | 8 | Planned |
| Financial testbed (minimal version built in parallel with CORE-003) | 9 | Planned |
| H1, H2, H3 experiments | 10–11 | Planned |
| Spacecraft validation | 12 | Planned |

## Writing order
The General Introduction and Part I are written first. Technical chapters are written as the corresponding implementation is completed. Chapter 11 is written only after the experiments have been run.

## Change control
Changes to this document are logged in `RESEARCH_LOG.md`. Scientific claims follow the rules in `EVIDENCE_REGISTER.md`.
