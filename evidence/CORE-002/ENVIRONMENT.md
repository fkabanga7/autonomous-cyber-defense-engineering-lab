# CORE-002 test environment

| Item | Value |
| --- | --- |
| Python | 3.14.6 (the project requires 3.12 or later) |
| Host | Darwin 24.6.0 arm64 |
| Test runner | unittest discovery |
| Command | PYTHONPATH=src python -m unittest discover -s tests -v |
| Dependencies | None beyond the Python standard library |

## Recorded runs
- UT-001 (2026-10-20) and UT-002 (2026-10-22): transcript in CORE-002-test-output.txt. These runs belong to the previous repository history; their exact revisions are not independently confirmed.
- UT-003 (2026-12-03 09:17:14 UTC): transcript in CORE-002-run-20261203.txt. Revision a932e7c41dfa0b7d79ca4b728b17c5b0f12837d2, clean working tree, 11 of 11 tests passed.

## Integrity
SHA256SUMS.txt lists the SHA-256 hash of each transcript. The hashes were computed at repository revision ab5406b9a6527e600eb7783b3d7acd4cd678618a. To verify, run these two commands from the repository root:

    cd evidence/CORE-002
    shasum -a 256 -c SHA256SUMS.txt

## Limits
Owner-provided terminal output, not independently verified. Engineering check only: no detection quality, safety assurance or cross-domain claim.
