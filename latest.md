# Cezar latest report

- **Generated (UTC):** 2026-12-28T06:02:14Z
- **Source repository:** primelayer-dev/Milesign
- **Workflow:** milesign-claude-codex-gate (3 steps: implement + implementation gate, cross-review + final gate, final report)
- **Task:** RC105 — final release candidate 1.0.6 / versionCode 11 (Android AAB for the owner's device test)
- **Source branch:** cez/24766a54 (local task branch; not pushed to origin)
- **Task base (integration head the task was told):** milesign/v1-integration @ 3ef28d16c8d7e054f40e3c9b06525fea3613b61c
- **Base ref for aggregate diff:** origin/main @ 9f86b3820051cb0b64d2ba668552143fd2e90165 (merge base = origin/main tip)
- **Head SHA:** 77f695c0e63d50d863cc8b9a0d5046aee047b987
- **Pull request:** none

## Diff statistics

- Task scope (3ef28d16c..head, 3 commits): 56 files changed, 2545 insertions(+), 553 deletions(-)
- Aggregate against origin/main: 13014 files changed, 16009773 insertions(+), 6336 deletions(-) across 3280 commits. The integration line has never been merged into main, so this count covers every earlier accepted task as well as RC105. Only the RC105 files are listed below.

Commits in task scope:
- 22f0ffeae — version commit: app version 1.0.5 → 1.0.6, versionCode 10 → 11 (this commit changes only app.json; its parent is the task base)
- d2c57495c — candidate record, nginx run, SBOM refresh, req-163 test amendment, inventory literal, owner's testing guide
- 77f695c0e — §10 report with gate summaries

## Changed files (task scope)

- `M` STATUS.md
- `M` artifacts/milesign/__tests__/spec/req-163.test.ts
- `M` artifacts/milesign/app.json
- `M` docs/localization_inventory.json
- `A` docs/qa/rc105_internal_testing.md
- `M` docs/release/RELEASE_CANDIDATE.md
- `A` orchestrator/evidence/RC105-gate/gate.sh
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/01-install.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/01b-install-local.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/02-check-react-types.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/03-lint.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/04-typecheck.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/05-criterion-suites.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/06-jest-full.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/06b-handoff-check.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/07-scripts-test.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/08-build.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/08b-typecheck-after-build.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/09-localization.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10-android-export.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10a-version-and-scope.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10a2-source-content.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10a3-lock-vs-rc104.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10b-no-schema-change.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10c-candidate-on-disk.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10c2-pdf-renderer-in-aab.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10c3-fcm-resources-in-aab.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10d-owner-document.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10e-no-credential-tracked.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/10f-pem-guard.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/11-git-diff-check.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/12-git-status.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/13-negative-controls.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/14-git-status-final.log
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/commit.txt
- `A` orchestrator/evidence/RC105-gate/logs-d2c57495/exits.txt
- `A` orchestrator/evidence/RC105-gate/negative-controls.sh
- `A` orchestrator/evidence/RC105-gate/summarize-logs.sh
- `A` orchestrator/evidence/RC105.json
- `M` orchestrator/evidence/T20-candidate/candidate.json
- `M` orchestrator/evidence/T20-candidate/logs/00-build.txt
- `M` orchestrator/evidence/T20-candidate/logs/01-web-export.log
- `M` orchestrator/evidence/T20-candidate/logs/02b-prebuild-tracked-diff.patch
- `M` orchestrator/evidence/T20-candidate/logs/03-gradle-bundle.log
- `M` orchestrator/evidence/T20-candidate/logs/05-merged-AndroidManifest.xml
- `M` orchestrator/evidence/T20-candidate/logs/06-record.log
- `M` orchestrator/evidence/T20-candidate/logs/07-leak-check.txt
- `M` orchestrator/evidence/T20-candidate/verify-nginx.json
- `M` orchestrator/evidence/T20-candidate/verify-nginx.txt
- `M` orchestrator/evidence/T21-sbom/bundle-packages.json
- `M` orchestrator/evidence/T21-sbom/licenses.json
- `M` orchestrator/evidence/T21-sbom/sbom.cdx.json
- `M` orchestrator/evidence/T21-sbom/secret-scan.json
- `M` orchestrator/evidence/T21-sbom/vulnerabilities.json
- `A` orchestrator/reports/RC105.md
- `M` orchestrator/reports/T21.md

Product code changed: app.json (version only). Test changed: req-163 (it now requires the candidate's own packages to appear in the lockfile/SBOM, which is stricter than before). No migration, server, lockfile or workspace change.

## Verified gates

| Gate | Measured commit | Where it ran | Result |
|---|---|---|---|
| Task gate kit (27 steps: install, react-types, lint, typecheck, criterion suites, full jest, scripts test, build, typecheck after build, localization, android export, version/scope, lockfile vs RC104, no schema change, candidate on disk + signer, PDF renderer in AAB, FCM resources in AAB, owner document, no credential tracked, pem-guard, diff-check, git status, negative controls) | d2c57495 | offload worker + VPS | all 27 steps exit 0; negative controls 15/15 |
| Implementation gate (cezar) | head 77f695c0 | offload worker | exit 0; jest 563/563 suites, 16923 passed, 13 skipped (16936 total) |
| Final automated verification (cezar) | head 77f695c0 | offload worker | exit 0; jest 563/563 suites, 16923 passed, 13 skipped (16936 total); build complete; pem-guard ok |
| Gate staleness check (product paths changed between gate commit d2c57495 and head) | d2c57495..head | local | empty, so the gate logs describe the final code |

Caveat: the cezar gate joins its steps with ';', so its exit code only reflects the last step. Lint and typecheck results fall outside the captured output of the cezar gates. The task gate kit records lint and typecheck as exit 0 at d2c57495. Product code did not change between d2c57495 and head.

Candidate: AAB 58,140,488 bytes, sha256 starts 4dd38b39. The gate read the signer back from the AAB: the Play upload certificate (CN=Milesign Upload, SHA-256 66:EA:57:37:…:A3:D6). Package app.milesign 1.0.6 / 11. The FCM resources google_app_id and gcm_defaultSenderId are present (values not printed).

## Review verdict

Cross-review (step 2): **PASS, no defects.** RC105.A1, A2, A4 and R pass. A3 passes on the record (the reviewer did not re-run req-167 and relied on the gate log). The reviewer checked the AAB signer and hash on disk independently. The lockfile differs from RC104 by exactly four owner-permitted packages (PDF renderer, nanoid, semver, google-signin). The req-163 edit was judged stricter, not weaker.

Final inspection (step 3): the worktree is clean and every acceptance criterion has evidence. **Ready for human review.** Nothing is merged and nothing is uploaded.

## Remaining risks

- The push-with-app-closed phone check (REC-151) can only pass once the PSH1 push sender is deployed: the Edge Function push-tick, migration 20261226090000 and its cron schedule. Its manifest says "not-approved, not-applied", and no registry task deploys it.
- The sign-up and reset e-mails in the app's language (REC-152) depend on the Supabase e-mail templates, not on the AAB. Subjects stay in English until the owner decides.
- The build took the public Supabase client values from the same source as RC104/RCT2, not from the newer publishable-key file (FX16/REC-154). RC105 has no dependency on FX16.
- req-163 is carried as CARRIED_SINCE_DEP1C_FX2. decode-uri-component 0.2.2 stays an owner-accepted risk until the Expo SDK update.
- Nobody has tested on a real device yet (T21D, the owner's step). If Play rejects versionCode 11, a new candidate is needed.

## Proposed next task (not created, not started)

**PSHM — read-only readiness manifest for the PSH1 push-sender deployment**

- **Purpose:** the owner's single device test (T21D) on this AAB includes "a push arrives with the app closed". That needs the PSH1 sender live in production. No registry task prepares it: the PSH1 manifest is "not-approved, not-applied", and RC105 §13 names this as the open dependency. Following the DXWM/RTWM2 pattern, prepare one verified package so the owner can approve the deployment with a single yes before T21D.
- **Scope:** read production only. Confirm that migration 20261226090000 is absent from the migration history, that the Edge Function push-tick and the cron job milesign-push-tick do not exist, and that pg_net/Vault are available. Re-hash the migration file and refresh the PSH1 deployment manifest and the owner's deployment steps document. No production write, no deploy, no app code change.
- **Acceptance criteria:** (1) the manifest names the migration file with an sha256 that matches the repository file, plus the read-only production readings and their timestamp; (2) a test pins the manifest to the file hash and the migration version; (3) the owner document lists the exact deployment and rollback steps; (4) a §10 report states that nothing was written to production.
- **Verification:** run the new manifest test and the existing PSH1 suites through heavy-run; check the production readings under a read-only role; make sure git diff shows no change under the app source or the supabase migrations; run pem-guard and the secret scan.
