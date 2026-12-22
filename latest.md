# Cesar latest report

- **Generated (UTC):** 2026-12-22T07:53:19Z
- **Source repository:** primelayer-dev/Milesign
- **Workflow:** milesign-claude-codex-gate (step 3 of 3: final report)
- **Task:** RT5 (F5) fact check: can a crew member capture records? (test and report only, no product change)
- **Source branch:** `cez/6a0d32ba` (local task branch, not pushed)
- **Base ref:** `milesign/v1-integration` at `b0ec157a69b9b7971cc7f46c774775d3cdc5e1ae`
- **Merge base with origin/main:** `9f86b3820051cb0b64d2ba668552143fd2e90165`
- **Head SHA:** `aa7390b29fff558823e629cf0156c75995e46ba3`
- **Pull request:** none

## Answer

**No.** An account that is only a team `member` or `manager` of a team engaged on a project as its contractor cannot create a photo + voice entry or submit work in that project. The team roster and the team-project engagement grant nothing in any row level security policy or in `utils/permissions.ts`. Such an account has no project role, and the project does not appear for it on any interface level. Only the project owner can make one named person a `contractor`. From then on that person can capture and submit only on the work items assigned to them.

## Diff statistics

- Task diff (base `b0ec157a` to head): 54 files changed, 1539 insertions, 0 deletions. 53 files are added and 1 is modified.
- Product code, policies and migrations: unchanged. No package.json, lockfile, app.json or `_layout.tsx` is touched.
- Aggregate diff against the origin/main merge base: 12189 files changed, 15930352 insertions, 6329 deletions. Almost all of it is the `milesign/v1-integration` line, which has not been merged to main. It is not this task's work.

## Changed files (base to head)

- `STATUS.md` (modified: one handoff row)
- `artifacts/milesign/__tests__/spec/rt5-crew-member-capture.test.ts` (added: the pinning test, 21 tests)
- `orchestrator/reports/RT5.md` (added: §10 report)
- `orchestrator/evidence/RT5.json` (added: RT5.A1–A4)
- `orchestrator/evidence/RT5-gate/` gate kit: `gate.sh`, `negative-controls.sh`, `control-c4.py`, `evidence-coverage.sh`, `summarize.sh`
- `orchestrator/evidence/RT5-gate/logs-9de5a208/`, `logs-629412c5/` and `logs-99051959/`. Each directory holds the log summaries `00-worker-prepare`, `01-typecheck`, `02-lint`, `03-criterion-suites`, `07-full-jest` (named `07-full-jest-same-tree` in the last two), `09-scope`, `10-handoff-check`, `11-pem-guard`, `12-git-diff-check`, `13-evidence-coverage`, `13b-install-local`, `13c-negative-controls` and `14-git-status` (all `.log`), plus `commit.txt` and `exits.txt`.

## Gates

| Gate | Measured commit | Result |
|---|---|---|
| Task gate 1 | `9de5a208` | FAILED, but only on step 13c, a misaimed negative control (kit fix). Full jest passed: 543/543 suites, 16619 passed, 13 skipped (16632 tests) |
| Task gate 2 | `629412c5` | FAILED, but only on step 13c, a pipefail/SIGPIPE bug in the kit (kit fix) |
| Task gate 3 | `99051959` | PASS, every step exit 0: typecheck, lint, 11 criterion suites (228 tests), scope, handoff, pem-guard, diff-check, evidence coverage, 4 negative controls, clean tree. Full jest was reused from gate 1, and the gate checked that the product tree is identical |
| Workflow implementation gate | branch head at that step | exit 0 |
| Workflow final gate | `aa7390b2` (head) | exit 0. Ran on the offload worker. Full jest 543/543 suites, 16619 passed, 13 skipped (16632 tests). Typecheck and build finished. pem-guard ok |
| Evidence coverage (re-run on head in this step) | `aa7390b2` | PASS: "RT5: every acceptance id covered" |
| Product tree identical, gate 3 to head | — | PASS: empty diff over artifacts, lib, scripts and the lock and workspace files |

## Review verdict

The independent review (workflow step 2) **approved**. It checked every database and app citation and found that no later migration supersedes them. It also confirmed the scope, the evidence coverage and the gate-log release assets. It found one wording error (a migration count of 117 that should be 116), and that fix is committed on head. Head is the commit the final gate measured.

## Remaining risks

- The report's §11 still says "No review has run yet". This went stale when step 2 ran. It is a wording issue and does not affect the result.
- The workflow final gate's exit code reflects only its last chained step. Lint exit 0 comes from task gate 3, which ran on an identical product tree, not from the final gate's own exit code.
- The answer comes from the committed migration chain, replayed in-memory. Production was not queried, by design.
- Observations O1 and O2 and proposal P1 in the report are owner decisions and were not built. O1: a named contractor cannot reach the photo + voice entry screen, because no route passes a work item. O2: Simple's "Stage ready" button has no role gate, but the server still refuses foreign items.
- The branch is not pushed and has no PR yet. Acceptance is pending the controller's verification.

## Ready for human review

Yes. The patch is a test plus a report, with no product change, and every gate on head is green.

## Proposed next task (not created or started)

**RT2: accept or return work on Simple without changing level (S-Accept, S-AcceptReturn).** It is next in the owner's recorded queue order: RT1, RT4, RT5, **RT2**, RT3.

- **Purpose:** on Simple, the push for submitted or resubmitted work should open the approved S-Accept surface instead of the off-level card.
- **Scope:** the Simple acceptance surface and its routing (`LEVEL_DOORS.simple` in `utils/navigationMap.ts`, notification-centre rows), the S-AcceptReturn sheet, and new strings in all 32 catalogs. No migration. Balanced, Advanced, the acceptance rules and the notification texts stay unchanged.
- **Acceptance criteria:**
  - RT2.A1: the push and notification-centre rows open S-Accept, and the level-reachability tests are updated.
  - RT2.A2: Accept and Return call the same acceptance mechanism as Balanced and Advanced, and a test shows it.
  - RT2.A3: Return opens S-AcceptReturn, and Later closes it.
  - RT2.A4: the decision takes 2 taps from the push.
  - RT2.A5: the DX comparison against both boards, light and dark, scores at least 90 %.
  - RT2.A6: nothing else changes.
  - RT2.A7: the full gate kit is green and the §10 report is complete.
- **Verification:** criterion suites and full jest through the offload runner, lint, typecheck, the DX compare for S-Accept and S-AcceptReturn (light and dark), and the RT2 evidence-coverage check on head.
