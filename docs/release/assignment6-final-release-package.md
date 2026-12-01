# Assignment 6 Final Release Package

| Field | Value |
|---|---|
| Owner | Victoria (Team Lead) |
| Backup | Bazid (Planning & Process Lead) |
| Last updated | 2026-12-01 |

Team 4, Calorie Counter Telegram Bot. This file lists what is on `main` at the final release tag `a6-final-release`. The exact commit is shown on the repository's Releases page.

## Release baseline
- Tag: `a6-final-release`, target `main`.
- Test suite on `main`, re-run 2026-11-30: `python -m unittest discover -s tests -t .` gives 112 tests, OK (93 baseline tests plus 19 in `tests/test_duplicate_updates.py`).
- Scope: one small fix (T-30 duplicate-update protection) and cleanup of existing evidence. No new features, no deployment.

## Merged Cycle 2 pull requests
| PR | What | Merge commit |
|---|---|---|
| #104 | T-30 duplicate-update protection with repeat-message tests | 6854497 |
| #105 | Cycle 1 postmortem | c3e9c02 |
| #106 | Demo script and presentation index | 90e4cc2 |
| #107 | Final test and CI evidence, Cycle 2 maturity summary, risk register cleanup | a4d62a7 |
| #108 | Final release notes, runbook, known limitations | 8d54674 |
| #109 | Rename of the re-estimation protocol file | 9dbc917 |
| #110 | Security checklist and defect summary | 3aef395 |
| #111 | Release notes and known limitations updated for T-30 | 5314656 |
| #112 | Demo script updated to 112 tests | be91293 |

## Evidence index (every file below is on `main`)
| Area | File |
|---|---|
| Release | docs/release/final-release-notes.md; docs/release/known-limitations.md; docs/release/cycle2-maturity-summary.md; docs/release/demo-script.md; docs/release/presentation-index.md |
| Planning | docs/planning/risk-register.md; docs/planning/re-estimation-protocol.md; docs/planning/re-estimation.md |
| Testing and quality | docs/testing/final-test-evidence.md; docs/testing/ci-evidence.md; docs/testing/runtime-evidence.md; docs/quality/defect-summary.md |
| Architecture | docs/architecture/architecture.md |
| Operations | docs/operations/runbook.md; docs/operations/postmortem-cycle1.md |
| Security | docs/security/security-checklist.md |
| AI use | docs/ai/ai-use-log.md; docs/ai/ai-policy.md |
| CI | .github/workflows/ci.yml |

## Not on main at the tag
- `docs/release/changed-files-since-a5.md` (assigned to Bazid, not merged). The Word document lists the changed files since A5 instead.
- `docs/observability/` does not exist. Runtime evidence is in `docs/testing/runtime-evidence.md`.
- Live Telegram verification, the deployed webhook and the USDA food lookup are deferred. See docs/release/known-limitations.md.
- The A5 tag was created as `A5Cycle1Release` (wrong name). It was not corrected.

## Process exception
On 2026-12-01 the team lead committed this file and the removal of two stray empty files directly to `main` without a pull request or a reviewer, because of the deadline. This breaks our no-self-merge rule (postmortem F-7). Nothing else changed in those commits.
