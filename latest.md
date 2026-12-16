# Cesar latest report

- **Generated (UTC):** 2026-12-16T00:21:00Z
- **Source repository:** primelayer-dev/Milesign
- **Workflow:** milesign-claude-codex-gate (step 3 of 3: final report)
- **Task:** RCT — closed-test release candidate (app 1.0.5 / versionCode 10)
- **Source branch:** cez/a317ac28 (local task branch; not pushed to origin)
- **Task base ref:** milesign/v1-integration at d6013b7e29c870d680519e378f13eba55250b1ce
- **origin/main:** 9f86b3820051cb0b64d2ba668552143fd2e90165 (merge base with HEAD = origin/main itself)
- **Head SHA:** e4dd17d2e66162c97f0f43896f7dea855ed4b0f8
- **Pull request:** none
- **Working tree:** clean

## Diff statistics

- Task diff (d6013b7e..HEAD, 4 commits): 71 files changed, 2325 insertions(+), 479 deletions(−)
- Product code changed: `artifacts/milesign/app.json` (version 1.0.4 → 1.0.5, versionCode 9 → 10) only. One criterion test was amended (`req-163.test.ts`, SBOM component lists). No change to the lockfile, workspace file, Supabase migrations or api-server.
- Aggregate vs origin/main (merge base 9f86b382..HEAD): 2994 commits, 11113 files, +15864108/−6324. That count is the whole integration line this branch is built on, not this task's work, so the files are not listed one by one.

## Commits after the task base

1. 0dcf1d75: version commit (app.json only; parent d6013b7e)
2. 83f11bc0: candidate record, nginx run, SBOM refresh, req-163 amend, inventory literal, owner's closed-testing guide
3. 29119703: gate 1 summaries, negative-controls kit (N8 heap), local gate script
4. e4dd17d2: §10 report, gate 1b summaries

## Changed files (task diff)

- `STATUS.md` (+1/−0)
- `artifacts/milesign/__tests__/spec/req-163.test.ts` (+15/−1)
- `artifacts/milesign/app.json` (+2/−2)
- `docs/localization_inventory.json` (+1/−1)
- `docs/qa/rct_closed_testing.md` (+131/−0)
- `docs/release/RELEASE_CANDIDATE.md` (+13/−14)
- `orchestrator/evidence/RCT-gate/gate-local.sh` (+81/−0)
- `orchestrator/evidence/RCT-gate/gate.sh` (+94/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/01b-install-local.log` (+28/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/06b-handoff-check.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/10a-version-and-scope.log` (+11/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/10a2-base-content.log` (+30/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/10a3-lock-delta-from-rc104.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/10b-no-schema-change.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/10c-candidate-on-disk.log` (+19/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/10c2-pdf-renderer-in-aab.log` (+12/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/10e-no-credential-tracked.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/10f-pem-guard.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/11-git-diff-check.log` (+6/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/12-git-status.log` (+6/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/13-negative-controls.log` (+32/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/14-git-status-final.log` (+6/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/commit.txt` (+6/−0)
- `orchestrator/evidence/RCT-gate/logs-29119703/exits.txt` (+26/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/01-install.log` (+47/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/01b-install-local.log` (+29/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/02-check-react-types.log` (+17/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/03-lint.log` (+12/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/04-typecheck.log` (+34/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/05-criterion-suites.log` (+49/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/06-jest-full.log` (+49/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/06b-handoff-check.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/07-scripts-test.log` (+47/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/08-build.log` (+47/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/08b-typecheck-after-build.log` (+34/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/09-localization.log` (+49/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10-android-export.log` (+47/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10a-version-and-scope.log` (+11/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10a2-base-content.log` (+30/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10a3-lock-delta-from-rc104.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10b-no-schema-change.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10c-candidate-on-disk.log` (+19/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10c2-pdf-renderer-in-aab.log` (+12/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10e-no-credential-tracked.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/10f-pem-guard.log` (+7/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/11-git-diff-check.log` (+6/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/12-git-status.log` (+6/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/13-negative-controls.log` (+62/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/14-git-status-final.log` (+6/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/commit.txt` (+6/−0)
- `orchestrator/evidence/RCT-gate/logs-83f11bc0/exits.txt` (+37/−0)
- `orchestrator/evidence/RCT-gate/negative-controls.sh` (+64/−0)
- `orchestrator/evidence/RCT-gate/summarize-logs.sh` (+30/−0)
- `orchestrator/evidence/RCT.json` (+35/−0)
- `orchestrator/evidence/T20-candidate/candidate.json` (+40/−30)
- `orchestrator/evidence/T20-candidate/logs/00-build.txt` (+7/−7)
- `orchestrator/evidence/T20-candidate/logs/01-web-export.log` (+47/−35)
- `orchestrator/evidence/T20-candidate/logs/02b-prebuild-tracked-diff.patch` (+5/−5)
- `orchestrator/evidence/T20-candidate/logs/03-gradle-bundle.log` (+365/−281)
- `orchestrator/evidence/T20-candidate/logs/05-merged-AndroidManifest.xml` (+2/−2)
- `orchestrator/evidence/T20-candidate/logs/06-record.log` (+1/−1)
- `orchestrator/evidence/T20-candidate/logs/07-leak-check.txt` (+1/−1)
- `orchestrator/evidence/T20-candidate/verify-nginx.json` (+10/−10)
- `orchestrator/evidence/T20-candidate/verify-nginx.txt` (+3/−3)
- `orchestrator/evidence/T21-sbom/bundle-packages.json` (+9/−8)
- `orchestrator/evidence/T21-sbom/licenses.json` (+9/−1)
- `orchestrator/evidence/T21-sbom/sbom.cdx.json` (+53/−8)
- `orchestrator/evidence/T21-sbom/secret-scan.json` (+10/−35)
- `orchestrator/evidence/T21-sbom/vulnerabilities.json` (+58/−7)
- `orchestrator/reports/RCT.md` (+297/−0)
- `orchestrator/reports/T21.md` (+33/−27)

## Verified gates

| Gate | Measured commit | Result |
|---|---|---|
| Final automated verification (cezar final-gate, offloaded worker) | e4dd17d2 | exit 0: install, lint, typecheck, full jest (524/524 suites; 16062 passed, 13 skipped, 16075 total), typecheck, build, diff checks, pem-guard ok |
| Implementation gate 1 | 83f11bc0 | 24/25 steps exit 0. lint 0, typecheck 0, criterion suites 8/8 (171 tests), full jest 524/524, build 0, localization 0, android export 0, candidate/AAB checks 0. Negative controls exit 1 (11/12): N8 ran out of heap on the VPS before any test ran |
| Implementation gate 1b (VPS-local steps) | 29119703 | 14/14 steps exit 0. Negative controls 12/12 |
| Evidence-coverage check (RCT.A1–A4, RCT.R) | e4dd17d2 | exit 0: "every acceptance id covered" |
| Product-code diff from gate 1 to HEAD (artifacts, lib, scripts, lockfile, workspace) | 83f11bc0..e4dd17d2 | empty |

**Candidate:** a signed AAB for app.milesign 1.0.5 / 10, built from 0dcf1d75. The signer was read back from the AAB: CN=Milesign Upload, certificate SHA-256 66:EA:57:…:A3:D6, matching the Play upload certificate. The AAB's sha256 (782b23ea…) and its size (57,747,912 bytes) match the committed candidate record. The PDF-renderer native code is present in the AAB.

**Review verdict:** approve. The cross-review found no defects: scope, the req-163 amendment (stricter, not weaker), the AAB hash and signer, and evidence coverage were each re-checked independently.

**Ready for human review:** yes. Controller acceptance and the owner's Play Console steps are still pending.

## Remaining risks

- The final-gate command joins its steps with `;`. Its exit code is therefore the exit code of the last step only. Lint and typecheck at e4dd17d2 were not checked by exit code. They are covered by gate 1's per-step exits on 83f11bc0, and no product code changed between 83f11bc0 and HEAD.
- This build lacks motion MO1–MO6 and Google sign-in (FX2); both are planned for RC105. It has not been tested on a device. Nothing has been uploaded to Play Console; the owner does that by hand.
- Gate 1's negative control N8 hit an environment limit (VPS heap). It was re-run with a 4 GB heap in gate 1b and passed 12/12.
- A criterion test was edited (req-163). The cross-review found it stricter, but the controller may still ask for its own gate on it.
- The build prints Metro warnings that several package versions differ from what the SDK expects (expo-asset, jest, jest-expo, @types/jest). These come from the base branch, not this task.

## Proposed next task (not created)

**Make the Milesign final gate fail on any failing step.**
- **Purpose:** The final-gate check in the cezar workflow milesign-claude-codex-gate runs install, lint, typecheck, jest, build and diff-check joined with `;`. Its exit code is the exit code of `git status --short` alone, so a failing lint, typecheck, jest or build can still report "exit 0".
- **Scope:** the final-gate command in that workflow definition only (the cezar workflow configuration, outside the product source). Join the steps with `&&` (or run `set -e` inside the offloaded command) so the first failing step's exit code is kept. Add the "fail if git status --short prints anything" check that the gate is missing now. Keep the steps and their order the same.
- **Acceptance criteria:** (1) on a clean head, the gate exits 0; (2) a head with a deliberate lint error makes the gate exit non-zero; (3) a head with a deliberately failing jest test makes it exit non-zero; (4) a dirty working tree makes it exit non-zero; (5) the pem-guard behaviour is unchanged.
- **Verification:** run the final-gate step on a clean throwaway branch (expect exit 0), then once each on throwaway commits that add an eslint violation, a failing test, and an untracked file (expect non-zero each time). Record the exit codes; delete the throwaway branches afterwards.
