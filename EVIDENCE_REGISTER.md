# ACDRL Evidence Register

Purpose: maintain verifiable research and engineering artifacts, and assess their suitability for GitHub, LinkedIn, scientific publication, and other public scientific or technical communication.

## Evidence table

| Evidence ID | Milestone / experiment | Artifact | Verification (commit, hash, DOI, etc.) | Status | Public sharing decision |
| --- | --- | --- | --- | --- | --- |
| ACDRL-EV-0001 | ACDRL-SETUP-001 | Initial research charter and governance documentation | Record Git commit after creation | Documentation only | May describe as project setup; not research validation |

| ACDRL-EV-0002 | ACDRL-CORE-002-UT-001 | Initial advisory-only core and local unit-test output | GitHub baseline commit `8c12e886b802cc046e8eb1aaaafa8726c594ac89`; test output archived in [`evidence/CORE-002/CORE-002-test-output.txt`](evidence/CORE-002/CORE-002-test-output.txt) (commit `a4aa2b4`); original run on 2026-10-20; local execution SHA not independently captured | **Engineering validation: 11/11 unit tests passed** | May state successful initial local unit tests; no claims of AI effectiveness, operational deployment, or proven cross-domain generalization |

## Evidence classes
- **Scientific:** protocols, hypotheses, mathematical models, controlled comparisons, statistics, limitations.
- **Engineering:** simulation code, tested components, architecture, CI, documented prototypes.
- **Reproducibility:** Git commits, dependencies, seeds, provenance, logs, dataset hashes, run instructions.
- **Dissemination:** manuscripts, presentations, published papers, releases.
- **Independent impact:** independently verifiable citations, use, collaboration, evaluation or adoption, if obtained.

## Communication rules
1. Publish only results actually obtained and checked.
2. Distinguish simulation findings from live operational validation.
3. Never publish secrets, sensitive vulnerabilities, restricted mission details, or confidential financial information.
4. A LinkedIn post may describe a completed milestone, not imply scientific novelty or peer review.
5. Keep the register focused on research quality, reproducibility, engineering evidence, and independently verifiable impact.

## Evidence entry template
- **ID / date / experiment:**
- **Claim supported:**
- **Artifact path / permanent link:**
- **Commit SHA / hash / DOI:**
- **Independent verification, if any:**
- **Limitations:**
- **Public disclosure review:**
- **Suitable for:** GitHub / LinkedIn / technical report / manuscript
