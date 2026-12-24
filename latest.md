# Cesar latest report

- **Generated (UTC):** 2026-12-24T09:22:00Z
- **Source repository:** primelayer-dev/Milesign
- **Workflow:** milesign-claude-codex-gate (step 3 of 3: final report)
- **Task:** RCT2 — closed-test release candidate 1.0.5 (10) with the full motion series and the sign-in fix, plus the owner's Play closed-testing guide
- **Source branch:** cez/6fd7cbb0 (local task branch; not pushed)
- **Task base:** milesign/v1-integration at 9bac92f739d7b3e0d5d2dd6177629d0ebc588c8e
- **Merge base with origin/main:** 9f86b3820051cb0b64d2ba668552143fd2e90165
- **Head SHA:** 949c0cbcbed35e028825917ce0896ff8aab776f8
- **Pull request:** none

## Diff statistics

- Task diff (base 9bac92f7 → head): 50 files changed, 1854 insertions, 487 deletions; 2 commits.
- Aggregate diff vs the origin/main merge base: 3216 commits, 12558 files changed (15961506 insertions, 6329 deletions). This is the whole unmerged integration line from earlier accepted tasks, not this task.
- No product file changed: the diff under artifacts/, lib/, scripts/, pnpm-lock.yaml and pnpm-workspace.yaml is empty; app.json stays 1.0.5 / versionCode 10.

## Changed files (task diff)

- STATUS.md
- docs/qa/rct_closed_testing.md
- docs/release/RELEASE_CANDIDATE.md
- orchestrator/evidence/RCT2-gate/gate.sh
- orchestrator/evidence/RCT2-gate/logs-374e99eb/01-install.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/01b-install-local.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/02-check-react-types.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/03-lint.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/04-typecheck.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/05-criterion-suites.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/06-jest-full.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/06b-handoff-check.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/07-scripts-test.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/08-build.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/08b-typecheck-after-build.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/09-localization.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10-android-export.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10a-version-and-scope.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10a2-source-content.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10a3-lock-equals-rct.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10b-no-schema-change.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10c-candidate-on-disk.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10c2-pdf-renderer-in-aab.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10d-owner-document.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10e-no-credential-tracked.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/10f-pem-guard.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/11-git-diff-check.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/12-git-status.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/13-negative-controls.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/14-git-status-final.log
- orchestrator/evidence/RCT2-gate/logs-374e99eb/commit.txt
- orchestrator/evidence/RCT2-gate/logs-374e99eb/exits.txt
- orchestrator/evidence/RCT2-gate/negative-controls.sh
- orchestrator/evidence/RCT2-gate/summarize-logs.sh
- orchestrator/evidence/RCT2.json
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
- orchestrator/reports/RCT2.md
- orchestrator/reports/T21.md

## Candidate (recorded in the task's evidence)

- Candidate id rc-1.0.5-10-9bac92f739d7, built from the integration head 9bac92f7 (history contains MO1–MO6, MO2F, FXA, RT1–RT5, RTW; no FX2 commit).
- AAB milesign-1.0.5-10-9bac92f.aab, 57,909,081 bytes, sha256 f678863286aa7b4e3181e5d1b56571b7c95bc37ab2d5f22fad4d81dff383c879.
- Signer read back from the AAB: the Play upload certificate (SHA-256 66:EA:57:…:A3:D6), app.milesign 1.0.5 / 10.
- Lockfile byte-identical to the previous candidate RCT (0dcf1d75), so the SBOM refresh needed no dependency change.
- No upload, no Play Console action, no production change.

## Verified gates

| Gate | Commit measured | Where | Status | Exit |
|---|---|---|---|---|
| Task gate (26 steps: install, react-types, lint, typecheck, criterion suites, full jest, handoff check, scripts test, build, localization, android export, version/scope, source content, lockfile, schema, candidate on disk, owner document, credential check, pem-guard, diff-check, status, negative controls) | 374e99eb | Mac worker (full jest), VPS (local steps) | PASS, 26/26 steps | 0 |
| Cezar implementation gate (install, lint, typecheck, full jest, typecheck, build, diff-check, status, pem-guard) | 949c0cbc | Mac worker | PASS | 0 |
| Cezar final gate (same steps) | 949c0cbc | Mac worker | PASS | 0 |
| Evidence-coverage check vs the live registry | 949c0cbc | VPS | "every acceptance id covered" | 0 |

- Freshness: the product-path diff between the gated commit 374e99eb and head 949c0cbc is empty (only the report and log summaries were added).
- Caveat: the cezar gate joins steps with ";", so its exit code reflects the last step; its captured tail shows the full jest summary passing, and lint/typecheck results come from the task gate's per-step exits.

## Test counts

- Full jest (task gate on 374e99eb, and the cezar final gate on 949c0cbc): 547/547 suites passed; 16,672 passed, 13 skipped, 16,685 total.
- Criterion suites (req-169, req-167, req-163, req-170, req-173, req-174 and others): 10/10 suites, 226/226 tests.
- Negative controls: 14 passed, 0 failed.
- Real-device checks: not run (the owner's single device test is on the final build RC105).

## Review verdict

- Cross-review step: no defects found; no files changed by the review.
- Acceptance RCT2.A1, A2, A3, A4 and R are marked verified in the evidence file, which matches the gate results above.
- Ready for human review: yes — as a release-candidate record and owner guide; the owner's Play upload is a separate manual step.

## Remaining risks

- A new moderate advisory GHSA-rfgr-cjwv-66j6 (semver 7.8.5, ReDoS in range parsing) is in the shipped android and web bundles; fixed in 7.8.6. Not triaged: a dependency change was outside this task's scope.
- No Google sign-in (FX2) in this build; it comes in the final build RC105.
- Push notifications will not arrive until the sender is deployed (unchanged from the previous candidates).
- If the earlier RCT file (same version 1.0.5 (10), with the sign-in bug) is uploaded by mistake, versionCode 10 is used up and a new candidate is needed; the owner guide opens with a warning against it.
- That 1.0.5 (10) was never uploaded is inferred from the registry and evidence; the Play Console itself was not reachable.

## Proposed next task

**DEP-SEMVER: triage and fix GHSA-rfgr-cjwv-66j6 before RC105**

- **Purpose:** the shipped bundles carry semver 7.8.5 with a known moderate advisory; the fixed release 7.8.6 is out, and RC105 is the last chance to ship without it.
- **Scope:** first an owner/coordinator decision recorded in the owner decisions file (bump vs accept with follow-up); if bump, only the semver resolution in pnpm-lock.yaml (a workspace override if a transitive pin needs it), the T21 SBOM/bundle-package and vulnerability evidence, and the req-163 lockfile pin it trips. No app code change, no app.json version change.
- **Acceptance criteria:** pnpm audit no longer reports GHSA-rfgr-cjwv-66j6 for the shipped closure (or the vulnerability record carries the owner's accept decision); the SBOM lists semver 7.8.6; req-163 and the lockfile-closure suites pass; the lockfile diff touches only semver entries; full jest green.
- **Verification:** pnpm install with a frozen lockfile; pnpm audit filtered to the advisory; the req-163 and SBOM criterion suites; the full jest through the offload worker; lint and typecheck; a lockfile diff check against the integration head.
- Not created or started.
