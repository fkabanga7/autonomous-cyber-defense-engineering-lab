# ACDRL Experiment Registry

No scientific experiments have been completed yet. This registry distinguishes planned work from validated findings.

| Experiment ID | Question | Protocol | Status | Evidence | Conclusion |
| --- | --- | --- | --- | --- | --- |
| ACDRL-FIN-001 | What financial payment-system boundary, threat scenarios, observations, defensive actions and hard constraints should the first testbed represent? | `research/protocols/ACDRL-FIN-001.md` (draft v0.1) | Planned; protocol drafted, not approved | None | Not evaluated |
| ACDRL-SYS-001 | What spacecraft/ground-segment system boundary and safety constraints should the second-domain simulator represent? | `research/protocols/ACDRL-SYS-001.md` (draft) | Planned (second domain) | None | Not evaluated |
| ACDRL-CORE-002-UT-001 | Does the initial advisory-only core pass its deterministic unit tests on the owner's Mac? | `PYTHONPATH=src python -m unittest discover -s tests -v` (engineering test procedure; not a scientific experiment protocol) | **Engineering unit tests: passed 2026-10-20** | Owner-provided terminal screenshot (not archived in repo); 11/11 `ok`, `OK`; baseline GitHub revision `8c12e886b802cc046e8eb1aaaafa8726c594ac89` (local HEAD at execution unconfirmed) | Selected unit tests passed; no scientific or operational effectiveness established |
| ACDRL-CORE-002-UT-002 | Does the CORE-002 suite pass again, with the source revision, interpreter version and working-tree state recorded? | `PYTHONPATH=src python -m unittest discover -s tests -v` (engineering test procedure) | **Engineering unit tests: passed 2026-10-22** | Owner-provided terminal screenshot (not archived in repo); report in `research/protocols/ACDRL-CORE-002_TEST_REPORT.md`; Git HEAD `8c12e886b802cc046e8eb1aaaafa8726c594ac89` of the previous repository history | 11/11 unit tests passed; transcript and screenshot not archived; no scientific or operational effectiveness established |
| ACDRL-CORE-002-UT-003 | Do the 11 CORE-002 unit tests pass at a recorded revision from a clean working tree? | `PYTHONPATH=src python -m unittest discover -s tests -v` (engineering test procedure) | **Engineering unit tests: passed 2026-12-03** | [`evidence/CORE-002/CORE-002-run-20261203.txt`](evidence/CORE-002/CORE-002-run-20261203.txt); revision `a932e7c41dfa0b7d79ca4b728b17c5b0f12837d2`; working tree clean | 11/11 unit tests passed; owner-provided terminal output, not independently verified; no scientific or operational effectiveness established |

## Required experiment record
- Experiment ID and owner
- Literature references and research gap assessment
- Research question and falsifiable hypothesis
- System boundary and threat model
- Independent/dependent variables and safety constraints
- Dataset/simulator version, provenance and integrity checks
- Baseline methods and justification
- Environment, dependency versions, configuration, random seeds
- Evaluation metrics and statistical methods
- Git commit and reproducible execution instructions
- Results, negative results, limitations, and decision

## Status vocabulary
**Planned → Protocol approved → Implementing → Evaluating → Reproduced → Reported**, or **Blocked / Superseded** with an explanation.

Never label a learning exercise or simulation output as a novel scientific contribution without substantiation.
