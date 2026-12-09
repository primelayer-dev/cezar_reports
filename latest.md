# Cezar latest report

Generation time (UTC): 2026-12-08T03:55:28Z
Source repository: primelayer-dev/Milesign
Workflow: milesign-claude-codex-gate
Task: RC104 internal-testing candidate inspection
Source branch: cez/25971bda
Base ref: main
Base SHA: 9f86b3820051cb0b64d2ba668552143fd2e90165
Head SHA: f498fd55d95c1c870c8e01e6ecfec435d3455532
Pull request: none

## Diff

Compared with the task integration baseline 2cea6f2350c6941ca6b2b4d2ced7102fbb026ca2: 54 files changed, 2,488 insertions, 421 deletions.

Changed files:

- STATUS.md
- artifacts/milesign/app.json
- docs/localization_inventory.json
- docs/qa/rc103_internal_testing.md
- docs/qa/rc104_internal_testing.md
- docs/release/RELEASE_CANDIDATE.md
- orchestrator/evidence/RC104-gate/gate.sh
- orchestrator/evidence/RC104-gate/logs-7ed526dc/01-install.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/01b-install-local.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/02-check-react-types.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/03-lint.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/04-typecheck.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/05-criterion-suites.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/06-jest-full.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/06b-handoff-check.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/07-scripts-test.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/08-build.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/08b-typecheck-after-build.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/09-localization.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/10-android-export.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/10a-version-and-scope.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/10a2-base-content.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/10b-no-schema-change.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/10c-candidate-on-disk.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/10d-public-site-zip.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/10e-no-credential-tracked.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/10f-pem-guard.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/11-git-diff-check.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/12-git-status.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/13-negative-controls.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/14-git-status-final.log
- orchestrator/evidence/RC104-gate/logs-7ed526dc/commit.txt
- orchestrator/evidence/RC104-gate/logs-7ed526dc/exits.txt
- orchestrator/evidence/RC104-gate/negative-controls.sh
- orchestrator/evidence/RC104-gate/summarize-logs.sh
- orchestrator/evidence/RC104.json
- orchestrator/evidence/RC104/check-public-site.cjs
- orchestrator/evidence/RC104/public-site.json
- orchestrator/evidence/T20-candidate/candidate.json
- orchestrator/evidence/T20-candidate/logs/00-build.txt
- orchestrator/evidence/T20-candidate/logs/01-web-export.log
- orchestrator/evidence/T20-candidate/logs/02b-prebuild-tracked-diff.patch
- orchestrator/evidence/T20-candidate/logs/03-gradle-bundle.log
- orchestrator/evidence/T20-candidate/logs/05-merged-AndroidManifest.xml
- orchestrator/evidence/T20-candidate/logs/06-record.log
- orchestrator/evidence/T20-candidate/logs/07-leak-check.txt
- orchestrator/evidence/T20-candidate/verify-nginx.json
- orchestrator/evidence/T20-candidate/verify-nginx.txt
- orchestrator/evidence/T21-sbom/bundle-packages.json
- orchestrator/evidence/T21-sbom/sbom.cdx.json
- orchestrator/evidence/T21-sbom/secret-scan.json
- orchestrator/evidence/T21-sbom/vulnerabilities.json
- orchestrator/reports/RC104.md
- orchestrator/reports/T21.md

## Verified gates

- Final gate: PASS, 24 steps passed and 0 failed on measured commit 7ed526dc25bc0aaa979e087bced6d37a0c576c3a.
- Criterion suites: PASS, 8 suites and 170 tests.
- Full Jest: PASS, 458 suites; 13,909 passed, 6 skipped, 0 failed.
- Localization: PASS, 22 suites and 1,766 tests.
- Lint: PASS.
- Typecheck: PASS.
- Web build and Android export: PASS.
- Candidate and signer checks: PASS; candidate metadata and artifact checks matched the recorded release candidate.
- Gate freshness and clean-worktree checks: PASS.
- Review verdict: approve.
- No pull request exists for this branch.

## Remaining risks

Internal testing has not started and no real-device verification has been performed. There is no public-release claim, Play Console action, deployment, or production mutation in this task.

## Proposed next technical task

Purpose: perform owner-controlled Internal testing verification of the RC104 candidate before any release decision.

Exact scope: install only the recorded RC104 AAB through Google Play Internal testing on two Android phones of different widths; check onboarding language → “Як ти працюєш?” → account → Simple, each Simple screen against its approved board, one-time permissions, A–Z country/currency/time-zone lists with country defaults, larger system font, and the release notes. Do not change product code, production data, Play release state, or public availability.

Acceptance criteria: both devices install version 1.0.4 / versionCode 9; all listed checks pass; any discrepancy is recorded as a blocker with device dimensions and reproduction; no release action is taken.

Verification evidence: candidate record and AAB hash/signature checks; approved-board comparison checklist; two-device screenshots/notes; final clean-worktree and secret-scan checks.
# Milesign DEP1b final inspection

- Generated (UTC): 2026-12-09T00:24:27Z
- Source repository: `primelayer-dev/Milesign`
- Workflow: `milesign-claude-codex-gate`
- Task title: Update shipped nanoid dependency
- Source branch: `cez/5c9bedd7`
- Base ref: `origin/main`
- Base SHA: `9f86b3820051cb0b64d2ba668552143fd2e90165`
- Head SHA: `f8d79d3c482e99e35168b6666d0e6aecbed973fb`
- Pull request: none found for this branch

## Diff

- Task diff from the stated DEP1b base: 47 files changed, 18,042 insertions, 7 deletions.
- Aggregate diff from the merge base with current `origin/main`: 9,846 files changed, 15,182,867 insertions, 6,091 deletions.

Changed files in the task diff:

```text
STATUS.md
artifacts/milesign/__tests__/spec/req-163.test.ts
orchestrator/evidence/DEP1b-gate/controls-d4e120a8/C1.log
orchestrator/evidence/DEP1b-gate/controls-d4e120a8/C2.log
orchestrator/evidence/DEP1b-gate/controls-d4e120a8/C3.log
orchestrator/evidence/DEP1b-gate/controls-d4e120a8/C4.log
orchestrator/evidence/DEP1b-gate/controls-d4e120a8/commit.txt
orchestrator/evidence/DEP1b-gate/controls-d4e120a8/controls.txt
orchestrator/evidence/DEP1b-gate/controls-d4e120a8/exits.txt
orchestrator/evidence/DEP1b-gate/gate.sh
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/00-clean-tree.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/01-typecheck.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/02-lint.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/03-criterion.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/04-accepted-flow.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/05-worker.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/06-jest-full.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/07-export-and-inspect.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/08-audit.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/09-triage.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/10-scope.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/11-diff-check.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/12-compare.log
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/commit.txt
orchestrator/evidence/DEP1b-gate/logs-d4e120a8/exits.txt
orchestrator/evidence/DEP1b-gate/negative-controls.sh
orchestrator/evidence/DEP1b-gate/rerun-e6cbec9f/commit.txt
orchestrator/evidence/DEP1b-gate/rerun-e6cbec9f/exits.txt
orchestrator/evidence/DEP1b-gate/rerun-e6cbec9f/two-suites-2.log
orchestrator/evidence/DEP1b-gate/rerun-e6cbec9f/two-suites.log
orchestrator/evidence/DEP1b-gate/summarize-logs.py
orchestrator/evidence/DEP1b.json
orchestrator/evidence/DEP1b/after/bundle-packages.json
orchestrator/evidence/DEP1b/after/export-and-inspect.log
orchestrator/evidence/DEP1b/after/nanoid-consumers.json
orchestrator/evidence/DEP1b/after/pnpm-audit.json
orchestrator/evidence/DEP1b/after/triage.json
orchestrator/evidence/DEP1b/before/bundle-packages.json
orchestrator/evidence/DEP1b/before/export-and-inspect.log
orchestrator/evidence/DEP1b/before/nanoid-consumers.json
orchestrator/evidence/DEP1b/before/pnpm-audit.json
orchestrator/evidence/DEP1b/before/triage.json
orchestrator/evidence/DEP1b/compare.cjs
orchestrator/evidence/DEP1b/nanoid-consumers.cjs
orchestrator/reports/DEP1b.md
pnpm-lock.yaml
pnpm-workspace.yaml
```

## Verified gates

The final gate measured commit `d4e120a8` and completed 13/13 steps with exit 0. The full test run reported 459/459 suites, 13,943 passed tests, and 6 skipped tests. The offloaded checks ran on the configured Mac worker.

| Check | Result | Exit |
|---|---:|---:|
| Typecheck | pass | 0 |
| Lint | pass | 0 |
| DEP1b criterion suites | 3 suites / 56 tests | 0 |
| Accepted-flow suites | 3 suites / 65 tests | 0 |
| Full Jest | 459 suites / 13,943 passed / 6 skipped | 0 |
| Android export and inspection | pass | 0 |
| Web export and inspection | pass | 0 |
| Dependency audit and artifact triage | pass; no new artifact advisory | 0 |
| Scope and diff checks | pass | 0 |
| Consumer/package comparison | 12 checks pass | 0 |
| Negative controls | 4/4 expected failures reproduced | 0 |
| Evidence coverage | all DEP1b criteria covered | 0 |

A later controller run experienced two screen-suite timeouts under worker load. Both affected suites passed twice on the same head in a focused rerun; this is recorded as an environmental risk, not converted into a gate pass.

## Review and risks

- Review verdict: approve; independent review found no verified defects.
- The high nanoid advisory is absent from shipped Android and web artifacts.
- Two decode-uri-component advisories remain unchanged and are owner-accepted until the planned Expo SDK update.
- The workspace still contains nanoid 3.3.16 for a build-tool path; it is not in the shipped artifacts.

## Proposed next technical task

Refresh the release-candidate SBOM and artifact inventory after DEP1b. Scope: regenerate only the T21 SBOM lock closure and Android/web bundle package inventories for the next release candidate, preserving the approved source tree and recording the nanoid 3.3.20 closure plus the two accepted decode-uri-component advisories. Acceptance: regenerated files are internally consistent, the four shipped consumers resolve nanoid at or above 3.3.18, no new artifact advisory appears, and unrelated product files remain byte-identical. Verification: run the existing T21 SBOM lock-closure and bundle-inspection checks, compare package inventories against the release-candidate baseline, run the dependency triage, and run the repository scope/diff check.
