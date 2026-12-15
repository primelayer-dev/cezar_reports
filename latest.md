# Cezar latest report

- **Generated (UTC):** 2026-12-15T04:48:19Z
- **Source repository:** primelayer-dev/Milesign
- **Workflow:** milesign-claude-codex-gate
- **Task:** DXM — the schema no design level writes: the event addressee (F8), the session-less invitation preview with the invitation card on the sign-in screen (B1-14), and the listings sort «more accepted works first» (B5-11); written and checked on a local replay only, packaged for the DXP production window
- **Source branch:** cez/a71b0b10 (not pushed; no pull request)
- **Base ref / SHA:** milesign/v1-integration @ 822d0839ada2b8b64e7d51c268ed4297c52199c9 (task base)
- **Merge base with origin/main:** 9f86b3820051cb0b64d2ba668552143fd2e90165
- **Head SHA:** 3000f2a0a8a8b026f08dca5aaaf3a95e38c086d1
- **Pull request:** none
- **Outcome:** **DONE. Gate green on the head commit, ready for human review.** The final automated gate passed on the head. The agent's own gate ran on 99458e09, and the product paths (artifacts, lib, scripts, lockfile, workspace file) are identical between that commit and the head: the diff between them over those paths is empty. The independent review found no defect. Nothing was applied to production.

## Diff statistics

- Task diff (base 822d0839 → head): 104 files changed, 35,829 insertions, 27,685 deletions; 7 commits. Most of the line count is the regenerated localization inventory (`docs/localization_inventory.json`, +27,868 / -27,316) and the DX comparison results.
- Aggregate vs origin/main merge base: 10,968 files changed (10,835 added, 132 modified, 1 deleted) across 2,977 commits. Almost all of this is the integration line, which hasn't been merged to main yet. It isn't this task's work, so it isn't listed file by file below.
- `pnpm-lock.yaml`: unchanged (no new dependency).
- Working tree: clean.

## Changed files (task diff)

| File | Lines |
|---|---|
| `STATUS.md` | +28 / -22 |
| `artifacts/milesign/__tests__/dx/dxm-invite-preview.test.tsx` | +57 / -0 |
| `artifacts/milesign/__tests__/dx/dxm-schema-features.test.tsx` | +44 / -0 |
| `artifacts/milesign/__tests__/dx/fixtures/B1-14-InviteSignIn.json` | +13 / -16 |
| `artifacts/milesign/__tests__/dx/fixtures/B1-15-InviteJoined.json` | +3 / -4 |
| `artifacts/milesign/__tests__/dx/support/dxEntrySeams.tsx` | +5 / -2 |
| `artifacts/milesign/__tests__/screens/dxm-invite-preview.screen.test.tsx` | +233 / -0 |
| `artifacts/milesign/__tests__/screens/dxm-schema-features.screen.test.tsx` | +276 / -0 |
| `artifacts/milesign/__tests__/screens/support/d09World.tsx` | +11 / -3 |
| `artifacts/milesign/__tests__/spec/dx5-g2-notification-types.test.ts` | +3 / -1 |
| `artifacts/milesign/__tests__/spec/dx5-schema-migrations.test.ts` | +3 / -1 |
| `artifacts/milesign/__tests__/spec/dxm-schema-migrations.test.ts` | +247 / -0 |
| `artifacts/milesign/__tests__/spec/f8-event-addressee.test.tsx` | +8 / -6 |
| `artifacts/milesign/__tests__/spec/req-106.test.ts` | +4 / -0 |
| `artifacts/milesign/__tests__/spec/req-119.test.ts` | +2 / -0 |
| `artifacts/milesign/__tests__/spec/req-158.test.ts` | +3 / -1 |
| `artifacts/milesign/__tests__/spec/req-37.test.ts` | +6 / -0 |
| `artifacts/milesign/__tests__/spec/req-38.test.ts` | +5 / -0 |
| `artifacts/milesign/__tests__/spec/req-41.test.ts` | +7 / -1 |
| `artifacts/milesign/__tests__/spec/req-56.test.ts` | +3 / -0 |
| `artifacts/milesign/__tests__/spec/req-88.test.ts` | +3 / -1 |
| `artifacts/milesign/__tests__/testUtils/laterPlannedMigrations.ts` | +4 / -1 |
| `artifacts/milesign/app/invite.tsx` | +30 / -9 |
| `artifacts/milesign/i18n/catalogs/ar.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/cs.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/da.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/de.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/en.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/es-MX.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/es.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/et.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/fr.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/hi.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/hu.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/id.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/it.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/ja.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/ko.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/lt.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/lv.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/nb.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/nl.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/pl.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/pt-BR.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/ro.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/sk.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/sv.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/th.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/tr.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/uk.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/vi.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/zh-Hans.ts` | +2 / -0 |
| `artifacts/milesign/i18n/catalogs/zh-Hant.ts` | +2 / -0 |
| `artifacts/milesign/i18n/serverMessages.ts` | +1 / -0 |
| `artifacts/milesign/services/participants.ts` | +7 / -0 |
| `artifacts/milesign/supabase/migrations/20261215090000_dxm_schema_pending.sql` | +421 / -0 |
| `artifacts/milesign/types/database.types.ts` | +8 / -0 |
| `artifacts/milesign/utils/eventAddressee.ts` | +5 / -2 |
| `artifacts/milesign/utils/marketplace.ts` | +7 / -1 |
| `artifacts/milesign/utils/offlineDomain.ts` | +3 / -2 |
| `docs/data_model_dictionary.md` | +4 / -2 |
| `docs/design/dx/results/simple-batch1.json` | +135 / -263 |
| `docs/design/dx/schema_pending.md` | +9 / -8 |
| `docs/design/dx/simple_batch1.md` | +3 / -3 |
| `docs/effects_matrix_d1_d2_d3.md` | +9 / -2 |
| `docs/localization_inventory.json` | +27868 / -27316 |
| `docs/release/dx_schema_window.md` | +47 / -0 |
| `orchestrator/evidence/DXM-gate/controls-21517137/c1-no-anon-grant.log` | +48 / -0 |
| `orchestrator/evidence/DXM-gate/controls-21517137/c2-anon-sees-closed-status.log` | +48 / -0 |
| `orchestrator/evidence/DXM-gate/controls-21517137/c3-card-not-drawn.log` | +48 / -0 |
| `orchestrator/evidence/DXM-gate/controls-21517137/c4-addressee-held.log` | +48 / -0 |
| `orchestrator/evidence/DXM-gate/controls-21517137/c5-policy-not-narrowed.log` | +48 / -0 |
| `orchestrator/evidence/DXM-gate/controls-21517137/c6-rollback-incomplete.log` | +33 / -0 |
| `orchestrator/evidence/DXM-gate/controls-21517137/commit.txt` | +1 / -0 |
| `orchestrator/evidence/DXM-gate/controls-21517137/exits.txt` | +7 / -0 |
| `orchestrator/evidence/DXM-gate/controls.sh` | +26 / -0 |
| `orchestrator/evidence/DXM-gate/files.txt` | +37 / -0 |
| `orchestrator/evidence/DXM-gate/gate.sh` | +22 / -0 |
| `orchestrator/evidence/DXM-gate/inventory-added.json` | +71 / -0 |
| `orchestrator/evidence/DXM-gate/logs-99458e09/00-worker-prepare.log` | +5 / -0 |
| `orchestrator/evidence/DXM-gate/logs-99458e09/01-typecheck.log` | +10 / -0 |
| `orchestrator/evidence/DXM-gate/logs-99458e09/02-lint.log` | +10 / -0 |
| `orchestrator/evidence/DXM-gate/logs-99458e09/03-criterion-and-affected.log` | +47 / -0 |
| `orchestrator/evidence/DXM-gate/logs-99458e09/04-full-jest.log` | +47 / -0 |
| `orchestrator/evidence/DXM-gate/logs-99458e09/05-scope.log` | +44 / -0 |
| `orchestrator/evidence/DXM-gate/logs-99458e09/commit.txt` | +1 / -0 |
| `orchestrator/evidence/DXM-gate/logs-99458e09/exits.txt` | +7 / -0 |
| `orchestrator/evidence/DXM-gate/make-inventory-added.py` | +33 / -0 |
| `orchestrator/evidence/DXM-gate/realign-inventory.cjs` | +44 / -0 |
| `orchestrator/evidence/DXM-gate/realign.sh` | +10 / -0 |
| `orchestrator/evidence/DXM-gate/summarize-logs.py` | +50 / -0 |
| `orchestrator/evidence/DXM-schema/build-manifest.mjs` | +159 / -0 |
| `orchestrator/evidence/DXM-schema/local-replay-reading.json` | +2316 / -0 |
| `orchestrator/evidence/DXM-schema/manifest.json` | +2347 / -0 |
| `orchestrator/evidence/DXM-schema/reading.sql` | +75 / -0 |
| `orchestrator/evidence/DXM-schema/rollback.sql` | +251 / -0 |
| `orchestrator/evidence/DXM.json` | +47 / -0 |
| `orchestrator/evidence/T04L-local/01-local-migration-history.json` | +6 / -2 |
| `orchestrator/evidence/T04L-local/02-local-d1-material-delete-activity.json` | +1 / -1 |
| `orchestrator/evidence/T04L-local/03-local-d2-nine-indexes.json` | +1 / -1 |
| `orchestrator/evidence/T04L-local/04-local-d3-expenses-category.json` | +1 / -1 |
| `orchestrator/evidence/T04L-local/env.txt` | +4 / -4 |
| `orchestrator/evidence/T18L-restore-rehearsal.json` | +9 / -9 |
| `orchestrator/reports/DXM.md` | +282 / -0 |

## Verified gates

| Gate | Commit measured | Result |
|---|---|---|
| Final automated verification (orchestrator): frozen install, lint, typecheck, full jest, workspace typecheck, production build, whitespace check, PEM guard | head 3000f2a0 (ran on the owner's Mac worker) | **exit 0**: full jest 522/522 suites, 16,036 passed, 13 skipped, 0 failed; the build completed; the PEM guard was clean |
| Implementation gate (orchestrator), same command | head 3000f2a0 | **exit 0**: full jest 522/522 suites, 16,036 passed, 13 skipped |
| Agent gate: typecheck | 99458e09 | exit 0 |
| Agent gate: lint (eslint, max warnings 0) | 99458e09 | exit 0 |
| Agent gate: criterion and affected suites | 99458e09 | exit 0: 60/60 suites, 1,803 passed, 2 skipped |
| Agent gate: full jest (Mac) | 99458e09 | exit 0: 522/522 suites |
| Negative controls (6 mutations, each must fail a criterion test) | 21517137 | 6/6 caught |
| Gate freshness: product paths changed between 99458e09 and head | — | none (empty diff) |

Note: the orchestrator gates run their steps in one chain, and their retained log tail doesn't show the lint step's own output. Lint is proven by the agent gate on 99458e09, which has identical product code.

## Acceptance criteria (evidence file vs. the gates above)

| Criterion | Status |
|---|---|
| DXM.A1: migration test on the local replay (before, after, rollback; RLS on new tables) | verified (criterion suite passed) |
| DXM.A2: every schema_pending entry works end to end, and each is marked done | verified |
| DXM.A3: req-47 (no definer routine returns phone or company) | verified |
| DXM.A4: the window document names the manifestSha256 | verified (68ac4ddd…; it matches the manifest file's sha256) |
| DXM.A5: no new dependency, req-163 unedited | verified (lockfile unchanged) |
| DXM.A6: signed out, a valid link shows the invitation card; B1-14 at 390×844 meets the threshold with no zone reserved; any other link shows nothing | verified (B1-14 scores 100 with the card) |
| DXM.R: committed §10 report | present |

One migration: version 20261215090000, sha256 d3524731d6d6bca301787d0783ff087f0e7c81de11e5bff6215eae0a2c534323. It's additive and was tested only on a throwaway local replay. The production manifest has approval null.

## Review verdict

**Approve (no verified defect).** This was an independent Claude Opus review, because Codex was usage-limited for this run. The reviewer checked:
- the migration against the prior function definitions (the signed-in preview path is unchanged apart from one appended column, and the listings query is unchanged apart from the new count);
- the app code;
- the amended accepted tests;
- gate freshness and the unchanged lockfile;
- that the manifest and migration hashes match.

The files were left unchanged.

## Remaining risks

- **Release order.** The app code on this branch sends the event addressee and asks for the invitation preview without a session. Any release that carries this code needs the DXM migration in production first. That happens in the DXP window, which needs the owner's approval of a manifest rebuilt from a live read-only reading. Until then, the integration line is ahead of the production schema.
- **Dark B1-14 is not re-measured.** The dark comparison results still record B1-14-InviteSignIn with the card's zone reserved. DXM's criterion covers the light 390×844 board only.
- **No device check.** All proofs are jest and pixel comparisons. Nothing ran on a phone.
- **Main is far behind.** origin/main is 2,977 commits behind this head. Merging the integration line to main is a separate and large step.

## Proposed next task (not created)

**DXM-D: re-measure dark B1-14 with the invitation card and drop its reserved zone.**
- **Purpose:** close the one comparison gap DXM leaves. The light B1-14 now meets the threshold with the card drawn, but the dark comparison manifest still scores B1-14 with the card's zone reserved. Under the owner's "everything as on the board, no reserved zones" rule, the dark record should measure the drawn card too.
- **Exact scope:**
  - `docs/design/dx/results/simple-dark.json`: the B1-14 entry, re-run on a commit that contains DXM.
  - The reserved-zone list and expectation in `artifacts/milesign/__tests__/dx/dxd-dark-scores.test.ts` for B1-14 only, citing the owner records that require it.
  - The matching line in `docs/design/dx/threshold.md`.
  - No product code, unless the dark render of the card fails the threshold. In that case, only dark tokens or the card's styling in `app/invite.tsx`.
- **Acceptance criteria:**
  - The dark B1-14-InviteSignIn at 390×844 is scored with no zone reserved and meets `docs/design/dx/threshold.md`.
  - Every other dark board's 390×844 score is unchanged.
  - 0 layout errors on the other six viewports.
  - The dark-scores test passes with B1-14 removed from the reserved set.
  - The lockfile is unchanged.
- **Verification commands:**
  - `pnpm --filter @workspace/milesign run dx:compare -- --level simple-dark --canvas <canvas> --out <outside-dir>`, run twice for determinism.
  - `pnpm --filter @workspace/milesign exec jest __tests__/dx/dxd-dark-scores.test.ts __tests__/dx/dxm-invite-preview.test.tsx`.
  - Typecheck and lint through the offload runner.
  - `git diff --quiet <base> HEAD -- pnpm-lock.yaml`.
