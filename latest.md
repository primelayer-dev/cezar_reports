# Cezar latest report

- **Generated (UTC):** 2026-12-14T05:36:35Z
- **Source repository:** primelayer-dev/Milesign
- **Workflow:** milesign-claude-codex-gate
- **Task:** RCC — one control native release build after DX5 (checks that the native PDF viewer library builds); audit, no Play upload, no phone
- **Source branch:** cez/810652dd (not pushed; no pull request)
- **Base ref / SHA:** milesign/v1-integration @ 14d46d1a7952a48530ecba103c9a002c6e5fdb16 (task base)
- **Merge base with origin/main:** 9f86b3820051cb0b64d2ba668552143fd2e90165
- **Head SHA:** a040f4abf56995dfdd736e819253c1eccf1be1c8
- **Pull request:** none

## Diff statistics

- Task diff (base 14d46d1a → head): 25 files changed, 801 insertions, 4 deletions; 5 commits.
- Aggregate vs origin/main merge base: 10,822 files and 2,939 commits. Almost all of this is the integration line, which hasn't been merged to main yet. It isn't this task's work.

## Changed files (task diff)

| File | Lines |
|---|---|
| `STATUS.md` | +1 / -0 |
| `artifacts/milesign/components/board/BoardRareG5A.tsx` | +2 / -2 |
| `artifacts/milesign/components/board/BoardRareP.tsx` | +2 / -2 |
| `orchestrator/evidence/RCC-gate/gate.sh` | +64 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/01-protected-unchanged.log` | +8 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/02-product-diff.log` | +13 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/03-aab-readback.log` | +23 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/04-pdf-renderer-in-aab.log` | +46 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/04b-control-rc104-aab.log` | +8 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/05-autolinking-captured.log` | +15 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/06-no-credential-tracked.log` | +7 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/07-pem-guard.log` | +7 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/07b-handoff-check.log` | +7 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/08-install.log` | +22 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/09-lint.log` | +12 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/10-typecheck.log` | +34 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/11-criterion-suites.log` | +49 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/12-jest-full.log` | +49 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/13-git-diff-check.log` | +6 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/14-git-status.log` | +6 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/commit.txt` | +6 / -0 |
| `orchestrator/evidence/RCC-gate/logs-93dd95a6/exits.txt` | +18 / -0 |
| `orchestrator/evidence/RCC-gate/summarize-logs.sh` | +30 / -0 |
| `orchestrator/evidence/RCC.json` | +23 / -0 |
| `orchestrator/reports/RCC.md` | +343 / -0 |

## Verified gates

| Gate | Commit | Result |
|---|---|---|
| Controller final gate (install, lint, typecheck, full jest, workspace typecheck, build, whitespace check, git status), run on the offload worker | a040f4ab (head) | **PASS**, exit 0 |
| Full jest in that final gate | a040f4ab | 513/513 suites; 15,971 passed, 10 skipped, 0 failed (15,981 total) |
| pem-guard (no PEM header literal) | a040f4ab | ok |
| Evidence coverage check (REC-49), re-run in this step | a040f4ab | "RCC: every acceptance id covered", exit 0 |
| Protected files (app.json, every package.json, lockfile, workspace file, T20 candidate record, docs/qa) unchanged since base, re-checked in this step | a040f4ab | no diff |
| Task's own 16-step gate kit | 93dd95a6 | PASS, 16/16 exit 0. It didn't measure the head because the two board files changed after it |
| Earlier controller final gates | 14d46d1a-based heads before the fix | FAIL: exit 2 (milesign typecheck TS2769, inherited from DX5); exit 1 (req-158 hit its 300 s timeout under -w 4; re-run alone on the same commit, it passed) |

## Build result (re-verified in this step)

- The release AAB was built natively from 14d46d1a with RC104's pipeline: build-candidate script → gradlew bundleRelease, BUILD SUCCESSFUL, 21 min 25 s end to end (Gradle 18 min 49 s).
- AAB: 57,741,668 bytes, sha256 9f65c68f13d87281841e87d957eaea81f362e6e5169d0cfbfb3b4cbad875b5ca. It stays on the build host, outside the repo.
- Signer certificate read back from the AAB: CN=Milesign Upload, SHA-256 66:EA:57:37:EA:70:C4:CF:58:D0:E0:74:D7:AC:EF:6B:25:82:1B:51:C6:4E:41:CC:71:83:62:B6:CC:F6:A3:D6.
- Native part of react-native-pdf-renderer, as reported by the task:
  - 34 classes in base/dex/classes2.dex.
  - The library ships no .so of its own; its codegen is in libappmodules.so for arm64-v8a and armeabi-v7a.
  - PdfRendererPackage is registered in the generated PackageList.
- Nothing was uploaded to Play and nothing was installed on a device. Production wasn't touched.

## Review verdict

Cross-review (3 rounds): approve after fixes. Round 1 found no defect. Round 2 found an inherited typecheck error and fixed it with a type-only cast. Round 3 corrected the report so it discloses that change. The final gate on the head is green. **Ready for human review.**

## Remaining risks

- The audit task was meant to be read-only for the product, but it contains a **type-only product change** in 2 files (BoardRareG5A.tsx, BoardRareP.tsx: a cast on boxShadow). There's no change to runtime behaviour or appearance. The report discloses it, but a human should accept it explicitly.
- The task's own committed gate logs measure 93dd95a6, not the head. The head is proven only by the controller final gate.
- PDF rendering on a real device is unverified. That's left to the final RC105 device tests.
- The AAB carries RC104's version (1.0.4 / 9), so it must never be uploaded.
- The req-158 suite runs close to its 300 s timeout under -w 4 (627 s once), so gates can flake.

## Proposed next task (not started)

**Make milesign typecheck deterministic regardless of whether expo-env.d.ts exists.**

- **Purpose:** On the base, milesign typecheck passed or failed depending on whether an earlier expo export had generated expo-env.d.ts. That cost RCC one gate round and forced an audit task to touch product files.
- **Scope:** the milesign typecheck setup (how expo-env.d.ts and its type references are provided), plus a sweep for other style-type errors that only appear with the Expo env types. No behaviour or visual change.
- **Acceptance criteria:**
  1. Typecheck gives the same result with and without a prior expo export.
  2. Typecheck exits 0 at integration head in both states.
  3. No lint, typecheck or test is weakened.
- **Verification:** run typecheck through heavy-run on a clean slot; run expo export, then typecheck again; then run lint and the related board suites. Both typecheck runs must exit 0.
