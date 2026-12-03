# ACDRL Research Log

Chronological, append-only record of significant project decisions, milestones, obstacles, and next actions.

## 2026-10-19 — ACDRL-SETUP-001 initiated
**Decision:** Use a formal research lifecycle and spacecraft-first, finance-second application sequence.

**Rationale:** A shared methodological core permits rigorous comparison of AI cyber defense across mission-critical environments without presuming cross-domain transfer.

**Repository audit:** GitHub repository located; initially public and empty, default branch `main`.

**Actions approved:** Create seven foundational text files.

**Research results:** None. No experiments have been conducted as part of this milestone.

**Next:** Review charter and roadmap; establish system boundary and literature-review protocol for ACDRL-SYS-001.


## 2026-10-19 — Architecture-first decision; ACDRL-CORE-001 authorized
**Decision:** Make the reusable, domain-independent cyber-defense framework the primary research and engineering product. Spacecraft and financial infrastructure will be separate validation domains.

**Reason:** Building a spacecraft simulator first could overfit the defense design to a single domain. Explicit interfaces, safety contracts and shared evaluation logic should be specified before substantial domain-specific implementation.

**Impact:** Revise the charter and roadmap; preserve existing spacecraft research documents without alteration; add core architecture, interface contracts and research protocol.

**Research results:** None. This is an architectural decision and documentation milestone, not empirical validation.

**Next:** Review common event/state/action schemas, develop deterministic advisory-only test fixtures, then plan the first Python implementation.

## 2026-10-20 — ACDRL-CORE-002 local unit-test validation
**Question:** Does the initial advisory-only core pass its first deterministic unit-test suite on the project owner's Mac?

**Evidence:** Owner-provided VS Code terminal screenshot, October 20, 2026, showing `PYTHONPATH=src python -m unittest discover -s tests -v`, eleven tests marked `ok`, `Ran 11 tests in 0.000s`, and `OK`. Screenshot was reviewed by the project owner; at the time of the run it had **not** been uploaded to the repository (the test output was archived later in `evidence/CORE-002/`).

**Environment reported:** Apple Silicon Mac (arm64); Python 3.14.6; activated project-local `.venv`; a local clone of the repository.

**Source revision:** `8c12e886b802cc046e8eb1aaaafa8726c594ac89` (GitHub `main` at the time the initial core implementation was committed). The screenshot shows the local branch tracking `origin/main` with a clean working tree before the run; an explicit `git rev-parse HEAD` at test time was not captured, so exact local test-run SHA is **not independently confirmed**.

**Result:** 11/11 existing unit tests passed, zero reported failures or errors. The tests cover selected input-validation cases, rule-based advisory decisions, deterministic output for identical fixtures, two synthetic domain IDs, and safety vetoes.

**Limitations:** Unit-test pass only; no measured detection accuracy, no production integration, no validated spacecraft/financial transfer, no external reproduction, and no autonomous operational actuation. Existing tests do not establish complete schema conformance or comprehensive security assurance.

**Next:** Preserve the result as an engineering baseline; collect `git rev-parse HEAD` and a machine-readable test log for stronger reproducibility; design CORE-003 stateful detection and policy controls.

## 2026-11-23 — Financial-first alignment and project restart (ACDRL-ALIGN-001)
**Decision:** Keep a domain-independent core; make critical financial payment systems the first validation testbed and spacecraft the second domain, evaluated last as an independent transfer study. This supersedes the 2026-10-19 spacecraft-first sequence while preserving its architecture-first principle.

**Further decisions:** Master language is French for drafting; this repository is English only. The general introduction is domain-neutral. Publication goal is three focused articles (H1; H2 and H3; H4) instead of a single large document. The literature review is completed before CORE-004 and CORE-005. A minimal financial testbed is built in parallel with CORE-003. The first experiment compares CORE-002 and CORE-003 (H1) under a preregistered protocol. A separate fraud-classification idea based on PaySim is set aside as not directly serving H1 to H4.

**Authorization:** Project owner authorized these repository modifications on 2026-11-23.

**Actions:** Aligned README, charter (v0.3) and roadmap (v0.4); corrected roadmap table defects (literal `\n` sequences, duplicate Phase 4, CORE-003 deliverables copied from CORE-001); added `docs/MASTER_FRAMEWORK.md` and `research/protocols/ACDRL-FIN-001.md` (draft); registered ACDRL-FIN-001.

**Git reference:** `ae2f0aa` (merged to `main`).

**Research results:** None. This is a governance and planning milestone.

**Next:** Review ACDRL-FIN-001; start the literature matrix; implement CORE-003 and the minimal financial generator.

## 2026-12-02 — Mathematics and AI placed first (ACDRL-ALIGN-002)
**Decision:** Place mathematics and AI, with their sub-domains, at the front of the research design. Part I of the master document now opens with the mathematical foundations (Chapter 1) and the AI and computational toolbox (Chapter 2), followed by the threat problem statement (Chapter 3) and the literature review (Chapter 4).

**Rationale:** Mathematics and AI structure everything that follows. The rule that each method is compared with a simpler baseline is kept as the evaluation discipline; it no longer reads as a condition of entry.

**Authorization:** Project owner authorized these repository modifications on 2026-12-02.

**Actions:** Updated README, charter objective 3 (charter v0.4) and `docs/MASTER_FRAMEWORK.md` (version 1.2, validated 13-chapter plan).

**Research results:** None. Planning and documentation change only.

**Git reference:** `8bae74c` (merged to `main`).

**Next:** Draft Part II of the master document; start the literature matrix.

## 2026-12-02 — Charter governance wording (ACDRL-ALIGN-003)
**Decision:** Make the charter governance rule independent of any single date: each owner authorization is recorded in this log, and changes beyond a recorded authorization require fresh approval.

**Authorization:** Project owner authorized these repository modifications on 2026-12-02.

**Actions:** Reworded the governance bullet in `PROJECT_CHARTER.md`.

**Research results:** None. Documentation change only.

**Next:** Publish release v0.1.0 on the resulting `main` commit; draft Part II of the master document.

## 2026-12-03 — Repository recreated (ACDRL-ALIGN-004)
**Decision:** Recreate the public repository from the current files as a single new history.

**Rationale:** The project owner wanted the public history to contain only owner-authored work. The earlier history could not be cleaned in place.

**Authorization:** Project owner authorized these repository modifications on 2026-12-03.

**Actions:** Deleted and recreated the repository under the same name; imported the files of the former `main` (revision `4db6bbb5870be6d7908f6b18a0d8bdca91de5764` of the previous history) as one commit.

**Provenance note:** Commit identifiers, pull request numbers and release references recorded in earlier entries and in the registers (for example `8c12e88`, `a4aa2b4`, `ae2f0aa`, `8bae74c`, `4db6bbb`) refer to the previous history, which is not retained in this repository. The content of the earlier evidence files is preserved.

**Research results:** None. Repository maintenance only.

**Next:** Recreate tag v0.1.0; run and record the CORE-002 unit tests from a clean tree in the new history (ACDRL-CORE-002-UT-003); continue with CORE-003.

## 2026-12-03 — CORE-002 test run from a clean tree (ACDRL-CORE-002-UT-003)
**Question:** Do the 11 CORE-002 unit tests pass on the owner's machine at a recorded Git revision, from a clean working tree? This is a new run, separate from UT-001 (2026-10-20) and UT-002 (2026-10-22), and it closes the gap noted on 2026-10-20, when the exact revision was not captured.

**Evidence:** `evidence/CORE-002/CORE-002-run-20261203.txt`, produced on the owner's machine with `PYTHONPATH=src python -m unittest discover -s tests -v`. It records the date (2026-12-03 09:17:14 UTC), host (Darwin 24.6.0 arm64), Python 3.14.6, Git revision `a932e7c41dfa0b7d79ca4b728b17c5b0f12837d2`, a working-tree status of 0 entries, the command, and the full output: eleven tests marked `ok`, `Ran 11 tests`, `OK`. The capture was written outside the repository first, so it did not alter the tree it describes.

**Authorization:** Project owner authorized these repository modifications on 2026-12-03.

**Actions:** Added the capture file; registered it as ACDRL-EV-0003 in `EVIDENCE_REGISTER.md` and as UT-002 and UT-003 in `EXPERIMENT_REGISTRY.md`; fixed the evidence table, where a blank line separated the first two rows from the third.

**Result / limitations:** 11/11 unit tests passed at the recorded revision. Owner-provided terminal output, not independently verified. Engineering check only: no detection quality, safety assurance, or cross-domain claim.

**Git reference:** the pull request that adds this entry, merged to `main`.

**Next:** Draft Part II of the master document; start the literature matrix; implement CORE-003.

## 2026-12-03 — Evidence folder: environment note and hashes (ACDRL-EVID-001)
**Decision:** Keep `evidence/CORE-002` small and verifiable: transcripts, a short environment note and SHA-256 hashes, linked from the README next to the 11/11 statement.

**Authorization:** Project owner authorized these repository modifications on 2026-12-03.

**Actions:** Added `evidence/CORE-002/ENVIRONMENT.md` and `evidence/CORE-002/SHA256SUMS.txt`; linked the folder from three README lines.

**Research results:** None. Documentation and integrity record only.

**Next:** Draft Part II of the master document; start the literature matrix; implement CORE-003.

## Log template
### YYYY-MM-DD — Milestone ID
- **Question or decision:**
- **Evidence consulted:**
- **Action taken:**
- **Result / limitation:**
- **Git reference:**
- **Next action:**
