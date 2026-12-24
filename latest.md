# Cesar latest report

- **Generated (UTC):** 2026-12-24T14:43:06Z
- **Source repository:** primelayer-dev/Milesign
- **Workflow:** milesign-claude-codex-gate (step 3 of 3: final report)
- **Task:** FX6K — the public site's assetlinks.json lists all three Play app signing keys and the upload key
- **Source branch:** cez/73e4983f (local task branch; not pushed)
- **Task base:** milesign/v1-integration at 15e9276ed21b7f8e10d5623e5b2f60e93056ec8e
- **Merge base with origin/main:** 9f86b3820051cb0b64d2ba668552143fd2e90165
- **Head SHA:** fb338c015a5674dae71070adbec7258603217c28
- **Pull request:** none

## Diff statistics

- Task diff (base 15e9276e → head): 39 files changed, 1388 insertions, 12 deletions; 2 commits (428db22a change, fb338c01 report and gate summaries).
- Aggregate diff vs the origin/main merge base: 3220 commits, 12617 files changed (15963638 insertions, 6329 deletions). This is the whole unmerged integration line from earlier accepted tasks, not this task.
- No product code changed: nothing under app/, components/, lib/, hooks/, utils/, constants/, services/ or i18n/; no app.json, lockfile, dependency or migration change; the T20 candidate record is byte-identical. The only shipped-file change is the site file .well-known/assetlinks.json (2 lines added: the Play classical key for Android 16 and lower, and the Play post-quantum key).
- Working tree clean.

## Changed files (task diff)

- STATUS.md
- artifacts/milesign/__tests__/spec/fx6-public-site-auth-pages.test.ts
- artifacts/milesign/__tests__/spec/fx6k-assetlinks-play-keys.test.ts
- artifacts/milesign/release/public-site/.well-known/assetlinks.json
- artifacts/milesign/release/public-site/README.md
- docs/auth/supabase_auth_url_config.md
- docs/notifications_delivery_setup.md
- docs/qa/rc103_internal_testing.md
- docs/release/SIGNING.md
- orchestrator/evidence/FX6K-gate/bundle-diff.sh
- orchestrator/evidence/FX6K-gate/gate.sh
- orchestrator/evidence/FX6K-gate/logs-428db22a/01-install.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/01b-install-local.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/02-check-react-types.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/03-lint.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/04-typecheck.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/05-criterion-suites.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/06-jest-full.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/06b-handoff-check.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/07-scripts-test.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/08-build.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/08b-typecheck-after-build.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/09-localization.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/10-android-export.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/10a-scope.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/10b-bundle-diff.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/10c-docs.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/10d-no-credential-tracked.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/10e-pem-guard.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/11-git-diff-check.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/12-git-status.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/13-negative-controls.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/14-git-status-final.log
- orchestrator/evidence/FX6K-gate/logs-428db22a/commit.txt
- orchestrator/evidence/FX6K-gate/logs-428db22a/exits.txt
- orchestrator/evidence/FX6K-gate/negative-controls.sh
- orchestrator/evidence/FX6K-gate/summarize-logs.sh
- orchestrator/evidence/FX6K.json
- orchestrator/reports/FX6K.md

## Verified gates

| Gate | Commit measured | Where | Status | Exit |
|---|---|---|---|---|
| Task gate (22 steps: install, react-types, lint, typecheck, criterion suites, full jest, handoff check, scripts test, build, typecheck after build, localization, android export, scope, public-site bundle diff, docs, no tracked credential, pem-guard, diff-check, status, negative controls, final status) | 428db22a | Mac worker (heavy steps), VPS (local steps) | PASS, 22/22 steps | 0 |
| Cezar implementation gate (install, lint, typecheck, full jest, typecheck, build, diff-check, status, pem-guard) | fb338c01 | Mac worker | PASS | 0 |
| Cezar final gate (same steps) | fb338c01 | Mac worker | PASS | 0 |
| Evidence-coverage check vs the live registry (re-run in this step) | fb338c01 | VPS | "every acceptance id covered" | 0 |

- Freshness: the diff under artifacts/, lib/, scripts/, pnpm-lock.yaml and pnpm-workspace.yaml between the gated commit 428db22a and head fb338c01 is empty (only the report and log summaries were added).
- Caveat: the cezar gate joins steps with ";", so its exit code reflects the last step. Its captured tail shows the full jest summary, both workspace typecheck runs, the build and pem-guard passing. Lint is outside the captured tail; the lint result comes from the task gate's per-step exits on 428db22a.
- Public-site bundle rebuilt on base and head: the two bundles differ only in .well-known/assetlinks.json.

## Test counts

- Full jest (task gate on 428db22a, and the cezar final gate on fb338c01): 548/548 suites passed; 16,687 passed, 13 skipped, 16,700 total.
- Criterion suites (new FX6K suite, the amended FX6 suite, FX6B–FX6G unedited, plus public-surface and req-167/169/173/174): 20/20 suites, 716/716 tests.
- Negative controls: 6/6 behaved as expected. Each of the three Play keys removed, the package changed, and the two-key base each failed on the intended assertion with 0 TypeScript errors (the two-key base was run against both suites).
- Real-device checks: not run (deviceVerified: no; App Links on a device are checked later in RC105).

## Review verdict

- Cross-review step: no defects found, no files changed. It re-ran both criterion suites on the Mac worker: 2/2 suites, 110/110 tests. One minor inaccuracy: one line range in the report is off by one line.
- Acceptance FX6K.A1, A2, A3, A4 and R are marked verified in the evidence file. This matches the gate results and the report, which states deviceVerified: no.
- One accepted test was amended, as the task ordered: the FX6.A3 fingerprint assertion in the FX6 suite now pins four fingerprints instead of two (REC-143).
- Ready for human review: yes.

## Remaining risks

- The live site still serves the old two-fingerprint file. The coordinator replaces it after acceptance, then checks three things: the URL answers 200 with application/json and no redirect, the body's sha256 equals the repository file's, and the Digital Asset Links list call shows all four fingerprints.
- The mapping of keys to Android versions comes from Play Console help and the page layout. It is not verified on a device, so App Links verification on Android 16 and lower stays unproven until RC105.
- Two docs still tell the owner that Google sign-in uses the browser flow and needs no Android OAuth client: the Google sign-in setup guide and §1 of the notifications/delivery setup doc. This predates FX6K and contradicts the owner's native ID-token decision (2026-11-26) and the three-Play-keys rule (2026-12-24).

## Proposed next task

**DOC-GSI: align the Google sign-in owner docs with the native ID-token flow and the four signing fingerprints**

- **Purpose:** the owner's console steps for Google sign-in still say to create only a Web client because "sign-in goes through the browser". The code comment in the auth flows says that browser flow was removed (FX1) and Google returns with the native ID-token flow (FX2), which needs Android OAuth clients for app.milesign. Under the 2026-12-24 rule those clients must use the SHA-1 of all three Play app signing keys plus the upload key. If the owner follows the current guide, Google sign-in will fail on Play installs.
- **Scope:** docs only. The Google sign-in setup guide and §1 of the notifications/delivery setup doc are rewritten to describe the native ID-token flow: a Web client for Supabase plus Android OAuth clients for app.milesign. The four SHA-1 values are taken from the signing record. No app code, app.json, lockfile or migration change. Any accepted test that pins these docs' text (for example the req-26 FCM suite) is checked first, and any amendment is listed with its reason.
- **Acceptance criteria:** neither doc says an Android client is unnecessary or that sign-in goes through the browser. Both name the four SHA-1 fingerprints (three Play keys with their Android versions, plus the upload key) and point to the signing record. A new spec test fails if any of the four SHA-1 values is missing or the "no Android client" wording returns. Negative controls (each SHA-1 removed, the old wording restored) fail with 0 TypeScript errors. Full jest is green.
- **Verification:** the new spec test and the req-26 suite through the offload worker; lint and typecheck; the full jest through the offload worker; a scope diff showing only docs, the new test and evidence files changed; the evidence-coverage check against the live registry.
- Not created or started.
