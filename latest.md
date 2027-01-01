# Cezar latest report

- Generated (UTC): 2027-01-01T11:04Z
- Source repository: primelayer-dev/Milesign
- Workflow: milesign-claude-codex-gate
- Task: FX19B — «Простий» level: returned work gets its own resubmit place (D1), and «Етап готовий — повідомити» starts and submits the person's unstarted works (D4)
- Source branch: cez/bf83daac (local task branch, not pushed)
- Base ref: milesign/v1-integration at 628ac5046fb5eab4d988d68dc84ac8d690633d37. origin/main 9f86b3820051 is an ancestor and is also the merge base. The diff against main covers the whole integration line: 13,538 files, 3,413 commits, +16,051,479 / −6,341.
- Head SHA: 51b7012f646bc0c3bf831dd3e0b2affee81439a1
- Pull request: none

## Diff against the task base (628ac504..head)
10 commits. 83 files changed: 40 added, 43 modified. +4,061 / −162.

Every changed file:

- Product code (artifacts/milesign):
  - app/(tabs)/notifications.tsx
  - components/board/BoardSimpleParts.tsx
  - components/notifications/InAppBanner.tsx
  - components/simple/SimpleNotebook.tsx
  - components/simple/SimpleReturnedWork.tsx (new)
  - components/simple/SimpleTask.tsx
  - components/simple/StageSubmitSheet.tsx
  - hooks/usePushNotifications.ts
  - hooks/useSimpleLevel.ts
  - utils/simpleAcceptance.ts
  - utils/simpleLevel.ts
- Catalogs (artifacts/milesign/i18n/catalogs, +3 lines each, 30 files): ar, cs, da, de, en, es-MX, es, et, fr, hi, hu, id, it, ja, ko, lt, lv, nb, nl, pl, pt-BR, ro, sk, sv, th, tr, uk, vi, zh-Hans, zh-Hant. ar-AE and en-GB hold only overrides of their base catalogs, so they have no change.
- Tests (artifacts/milesign/__tests__, all new):
  - screens/fx19b-simple-returned-work.screen.test.tsx
  - screens/fx19b-simple-start-and-submit.screen.test.tsx
  - screens/support/simpleAcceptanceServer.ts
  - spec/fx19b-simple-words-and-look.test.ts
- Docs:
  - STATUS.md
  - docs/design/dx/board_differences_simple.md
  - docs/design/dx/features_simple.md
  - docs/localization_inventory.json
- Report and evidence:
  - orchestrator/reports/FX19B.md
  - orchestrator/evidence/FX19B.json
  - orchestrator/evidence/FX19B-gate/: gate.sh, evidence-coverage.sh, categorise-added.cjs, realign.sh, realign-inventory.cjs, inventory-added.json
  - orchestrator/evidence/FX19B-gate/logs-0631d608/: commit.txt, exits.txt and 24 trimmed log summaries (00-sha, 01-install, 01b-install-local, 02-check-react-types, 03-lint, 04-typecheck, 04b-handoff-check-early, 05-criterion-suites, 05b-rules-suites, 06-jest-full-s1, 06-jest-full-s2, 06-jest-full-s3, 06b-handoff-check, 07-scripts-test, 08-build, 08b-typecheck-after-build, 09-localization, 10-android-export, 10a-scope, 10d-evidence-coverage, 10f-pem-guard, 11-git-diff-check, 12-git-status, 14-git-status-final)

## Gates

### Task gate kit
Measured on 0631d608. Between it and the head, no product, lib, script or lockfile file changed: that diff was checked and is empty.

Every step exited 0:

| Step | Result |
|---|---|
| install | exit 0 |
| react-types | exit 0 |
| lint | exit 0 |
| typecheck | exit 0 |
| criterion suites | 3/3 suites, 29/29 tests |
| rules suites against the real migrations (req-62/63/64/65/113) | 5/5 suites, 80/80 tests |
| full jest, 3 shards on the offload worker | 590/590 suites; 17,270 passed, 13 skipped, 0 failed |
| scripts test | exit 0 |
| build | exit 0 |
| typecheck after build | exit 0 |
| localization | 22/22 suites, 1,766 tests |
| android export | exit 0 |
| scope (no dependency, app config or migration change) | exit 0 |
| evidence coverage | exit 0 |
| pem-guard | exit 0 |
| diff --check | exit 0 |
| clean tree | exit 0 |

The gate-log asset on the draft status release has the same sha256 as the report states.

### Cezar gates on the head (51b7012f)
- Implementation gate: exit 0, with full jest 590/590 suites (17,270 passed, 13 skipped) and pem-guard ok.
- Final gate: exit 0, with full jest 590/590 suites (17,270 passed, 13 skipped), typecheck done, build done and pem-guard ok.

Cezar joins the final-gate steps with ';', so its exit code reflects only the last step. Lint on this product code is proven by the task gate above.

### RED on the start head (628ac504, tests only copied in)
- D1 + D4 suites: 17 failed, 3 passed of 20.
- W suite: 6 failed, 3 passed of 9.

The tests that pass on the start head check behaviour that is deliberately kept.

### Evidence coverage at the head
Every acceptance id is covered (FX19B.D1, D4, W, R), each with verified true.

## Review verdict
The independent review (Claude Opus, because codex was usage-limited) found no defects to change. Two points it noted:

- The spec lists «a dependency» as a server refusal, but the migrations have no such check. The code wins here, and the report says so.
- A returned work in a non-current stage is reached from the notification or from that stage's own screen, not from the «Блокнот» card. This matches the spec wording.

Verdict: ready for human review.

## Remaining risks
- Nothing was run on a phone or an emulator. The emulator scenario 8 belongs to FX19C. Jest in Node alone does not prove behaviour on a device.
- After an offline restart, a returned work's reason is not kept on the device. It comes from the server and lives only in the running app's cache. This is listed as a proposal for the owner and was not built.
- The report's per-suite RED table (D1 8 of 9, D4 7 of 9) does not match the logged aggregate for the same run (17 failed of 20). Minor, only in the report text.
- The task branch is not pushed and has no PR. It is integrated only by the controller.

## Proposed next task
FX19C: the owner's way to a waiting submission on «Простий» (D5), plus emulator scenario 8 to the end.

- Purpose: finish the REC-162 spec before build 1.0.7. Today the owner reaches a waiting submission only from the notification.
- Scope:
  - On «Простий», in the card «Зараз робимо», the owner and a trusted reviewer see "stage submitted" and the button «Перевірити роботу». It opens the existing acceptance screen (S-Accept).
  - Several waiting submissions come oldest first.
  - The owner no longer sees the switched-off contractor button, unless they perform works themselves.
  - A viewer sees neither button.
  - The new words go into every catalog.
  - No server rule, migration or dependency change. Starts from a head that contains FX19B.
- Acceptance criteria:
  - RED→GREEN screen tests for owner, trusted person and viewer, on the real «Блокнот» with the real router.
  - Words and look checked in light and dark, at the largest font, with 48 dp targets.
  - Emulator scenario 8 runs on a new build, both accounts on «Простий»: planned work → submitted → returned with a reason → corrected and resubmitted → owner accepts from «Блокнот». Each step is in the database exactly once.
  - A §10 report and an evidence file covering every criterion.
- Verification: the new D5 screen suite and the words suite via the offload runner; the FX19B suites as regression; the full gate kit (lint, typecheck, full jest, build, android export, localization, evidence coverage); and the emulator scenario 8 log from the e2e probe kit.
