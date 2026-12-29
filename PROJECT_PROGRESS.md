# Project Progress - SAM_IFC (2026-Q4)

## Q4 release merged into master (SAM_IFC#13) - 2026-12-29

- **PR/status:** [SAM_IFC#13](https://github.com/SAM-BIM/SAM_IFC/pull/13) merged into `master` at `3636c2953716eaca76cbc7f0211e8cd0b719795b` on 2026-12-29.
- **Work:** promoted `release/2026-Q4` (`867a01f4df22dc6c254ac28eb5e1cc4efb123be7`) into `master` with a merge commit. The merge tree equals the release tree.
- **Decisions:** the release branch is `sow/2026-Q4` without the internal agent and continuity files; other internal-looking documentation is retained, and non-essential documentation housekeeping is deferred to Q1 (owner, 2026-12-29).
- **Validation:** push-to-`master` runs on the merge commit: [Build (Windows) success](https://github.com/SAM-BIM/SAM_IFC/actions/runs/52542181639).
- **Remaining gaps:** Not done, as instructed: installer, tags, publication, deployment, quarter freeze, Q1 bootstrap. `sow/2026-Q4` and `release/2026-Q4` are kept.
- **Follow-up:** none for this merge. Installer, tags and publication remain a separate owner decision.

## Q4 agent instructions rollout closeout - 2026-10-12

- SAM-BIM/SAM_IFC#11 merged as `d0d19cd1ea8aa37e584de6264c639c7acb0817e9` (merge commit pinned to approved head `4afc55e1a3fbc9e0f9c46fac3523576fd7a0f65a`; base `sow/2026-Q4` `a3f925b4178d5e53607b8e2c28088f4b56c22807`; validated content `81bf88680ac645be2751981abc3bca385f6da96d`). Owner-authorized 2026-10-12 after an independent review (`AGENT_ROLLOUT_REVIEW_2026-10-12.md`, local to the owner's workspace, not committed).
- Docs only: AGENTS.md, CLAUDE.md, plus the rollout record `documentation/Agent-Continuity-Rollout-Q4.md`. No product code, build, workflow, dependency pin or tool changed; this closeout is the only `PROJECT_PROGRESS.md` change.
- Validation: local documentation checks and commands are in `documentation/Agent-Continuity-Rollout-Q4.md` (`git diff --check`, file scope, UTF-8/LF/no BOM, import). Hosted checks at the approved head: build success (run 38257950149); spdx success (run 38257950245). Dependency selection: dependency clones in the build log: SAM @ sow/2026-Q4.
- Cleanup: remote docs/agent-instructions-rollout-q4 deleted with an expected-SHA lease on 4afc55e1a3fbc9e0f9c46fac3523576fd7a0f65a after confirming it is contained in sow/2026-Q4 and no open PR uses it as head or base; the local branch and its worktree are preserved (worktree in use). Other branches, worktrees and the frozen quarters were not touched.
- Remaining gaps: no agent-client behaviour or token benchmark has been run.
- Exact next step: Continue from the shared `AGENTS.md`. Open item carried from the pilots: verify on each installed agent client, in a fresh Q4 session, that it follows the instructions without loading the full progress history, and record the result.

## Icon migration closeout — 2026-10-11

- [SAM_IFC#10](https://github.com/SAM-BIM/SAM_IFC/pull/10) merged as `a8aa2f35fe74829c750a22fc49867c1a6f16134e`; owner authorized merging after green/safe validation. Feature branch preserved.
- Completed frozen SAM#179 glyph/palette/badge migration; component GUIDs, APIs, namespaces, metadata and behavior preserved. Icon resources, manifests/generation kit, token assignments and PR validation record changed; no unrelated production refactor.
- Fresh local `Release` build PASS; source guard 4 token swaps / 0 non-icon C# changes (standard SPDX headers and additive resource properties excepted); 4 resource references / 0 errors. Final-head GitHub checks passed before merge. Available regression test results are recorded in `documentation/Icon-Migration-Validation-2026-10-11.md`; hosted Rhino smoke is not claimed as a fresh pass.
- Revit-family additional builds: 2025/2027 passed where applicable. OCCT native build and native integration cases were not required for resource-only changes; skips remain documented.
- Remaining: no known blocker for this merged icon PR. SAM_Building and separate local test/environment failures elsewhere remain tracked in the organisation audit; unrelated PR9 is not merged by this task. All network operations target SAM-BIM; historical external integration/attribution text is unchanged.
- Exact next step: owner visual review of merged icons in the installed host, then continue other work from current Q4. No installer/submodule repin is included in this closeout.


## Branch

`sow/2026-Q4` - bootstrapped 2026-10-06 from `master` `14ae71ab`. Frozen Q3 record: `sow/2026-Q3` @ `7b21c3c1` (not modified).

## Last updated

2026-10-06 (Q4 icon-redesign pilot migration).

## Current status

Q4 branch cut from `master` `14ae71ab`, which is the exact commit pinned in SAM_Deploy's frozen Q3 baseline (`v20261006.1`). Bootstrap added only internal docs (this file, `AGENTS.md`). No product source changed. No Q4 product work has started.

## Q4 priorities

Not yet set by the owner. Record them here at the first Q4 planning pass. Known carry-over work is listed below.

## Known carry-over work

- **SAM Grasshopper icon redesign - PR #8** (`feature/sam-gh-icon-redesign` @ `b44e1d30`, open, base `sow/2026-Q3`, not merged). Analysed 2026-10-06: the branch carries only its own 4 icon-only commits (`9e71cd8`, `af929d6`, `09e4e50`, `b44e1d3`) on top of Q3 commit `50c128d8`. Those commits are not reachable from `sow/2026-Q4` (Q4 is built on the promoted `master` line), so a plain retarget would list 9 commits. Replaying exactly those commits onto `sow/2026-Q4` @ `03c5dd4e` is conflict-free (verified commit-by-commit with `git merge-tree`; identical to the net-diff merge). Planned action: rebase-onto Q4 as a new branch + PR, then close this one; owner-approved controlled task, not yet executed. **Update:** pilot-migrated; replacement Q4 PR SAM_IFC#10 (see the pilot migration section); this old PR stays open for now.

## Repository-specific next steps

- Await Q4 planning. Open PRs for Q4 work against `sow/2026-Q4`.
- Follow the continuity convention in `AGENTS.md` for every PR and closeout.

## Decisions / assumptions

- Q4 base is `master` `14ae71ab`; the internal files were recovered from `sow/2026-Q3` into this branch only, never onto `master`.
- Q4 history intentionally does not contain the Q3 branch history (the maintained `master` is the promoted Q3 line, which is not a descendant of `sow/2026-Q3`); the frozen `sow/2026-Q3` branch is the permanent record.
- Historical Q2/Q3 content below is kept as evidence; its branch names, SHAs and next steps describe Q3 and are not current instructions.

## Validation

- Bootstrap verified 2026-10-06: `sow/2026-Q4` was created at exactly `14ae71ab` and the push was a normal (non-forced) branch creation.

## Issues / blockers

- None at bootstrap.

## Next step

- Owner to set Q4 priorities; then start the first Q4 task from this branch.

## Q4 operational cleanup (2026-10-06)

- Reviewed every active Q2/Q3 reference in this repository on `sow/2026-Q4` (workflow branch filters, dependency-branch resolution, `.gitmodules`/validation, docs). Historical Q2/Q3 mentions (feature documentation records, the frozen Q3 section below) are intentionally unchanged.
- Changed (`03c5dd4`): removed the dead `$candidates += 'sow/2026-Q2'` fallback from the dependency-branch resolution in `.github/workflows/build.yml`. No dependency repository has a `sow/2026-Q2` branch, so the entry never matched and resolution already fell through to the default branch; behaviour is unchanged (PR head ref, current sow ref, then the dependency's default branch) and no per-quarter edit is needed.
- Checked, no action: the `github.repository_owner == 'SAM-BIM'` build guard (intentional; its comment names HoareLea only to explain why the guard exists), CODEOWNERS (SAM-BIM owners), and workflow secrets (no HoareLea-named secret). The local `upstream` (HoareLea) remote is preserved.
- Carry-over: **SAM Grasshopper icon redesign - PR #8** (`feature/sam-gh-icon-redesign` @ `b44e1d30`, open, base `sow/2026-Q3`, not merged). Analysed 2026-10-06: the branch carries only its own 4 icon-only commits (`9e71cd8`, `af929d6`, `09e4e50`, `b44e1d3`) on top of Q3 commit `50c128d8`. Those commits are not reachable from `sow/2026-Q4` (Q4 is built on the promoted `master` line), so a plain retarget would list 9 commits. Replaying exactly those commits onto `sow/2026-Q4` @ `03c5dd4e` is conflict-free (verified commit-by-commit with `git merge-tree`; identical to the net-diff merge). Planned action: rebase-onto Q4 as a new branch + PR, then close this one; owner-approved controlled task, not yet executed.
- Full cross-repository record, migration table and owner decisions: `SAM_Deploy:sow/2026-Q4` `PROJECT_PROGRESS.md`.

## Q4 icon-redesign pilot migration (2026-10-06)

- Old PR: SAM-BIM/SAM_IFC#8 (`feature/sam-gh-icon-redesign` @ `b44e1d30`, base `sow/2026-Q3`) - **preserved, open, untouched**.
- New branch `feature/sam-gh-icon-redesign-q4` cut from `sow/2026-Q4` @ `780b2f03`; new PR **SAM-BIM/SAM_IFC#10** (base `sow/2026-Q4`), feature head `ac3e9b23`. **Not merged.**
- Replayed (old -> new, `cherry-pick -x`): `9e71cd8`->`23ddd5d`, `af929d6`->`409ae36`, `09e4e50`->`6336582`, `b44e1d3`->`dd7bfe4`; plus one new docs commit `ac3e9b2` pointing the PR record at the new PR. No Q3 history imported.
- Verified before push: result tree identical to the net-diff merge of the old feature onto Q4; Q4 feature diff has the same `git patch-id`, file set, numstat and blobs (all PNGs) as the old PR's feature diff; no workflow/`.gitmodules`/`AGENTS.md`/`PROJECT_PROGRESS.md` changes. Inherited from the old commits (identical in both diffs, not fixed): `git diff --check` trailing-whitespace notes in generated `Resources.Designer.cs` and `review/REVIEW.md`.
- Validation: `tools/check_source.py origin/sow/2026-Q4` OK, `tools/check_assemblies.py` OK, local `dotnet build SAM_IFC.sln -c Debug` 0 errors; PR CI `build` and `spdx` green.
- Next: owner decides whether/when to close the old PR; merge remains the maintainer's call.

---

# Historical record - 2026-Q3 (frozen)

Source: last revision of the file on `sow/2026-Q3`, commit `b3e7ab3` (the file was removed from the Q3 tip by `7b21c3c`; `sow/2026-Q3` tip is `7b21c3c1`). Preserved verbatim except that heading levels are shifted down one. Everything below describes Q3 and is not a current instruction.

## Project Progress

### Branch
`sow/2026-Q3`

### Last updated
2026-09-22 - app.config cleanup merged

### Current status
Part of the repo-family .NET Framework `app.config` cleanup: base [SAM#126](https://github.com/SAM-BIM/SAM/pull/126) plus 17 sibling PRs, all merged into `sow/2026-Q3` on 2026-09-22 (SAM first), with their branches deleted.

### Completed
- [SAM_IFC#6](https://github.com/SAM-BIM/SAM_IFC/pull/6) merged as `cd9bffba`: removed dead .NET Framework `app.config` files.

### Decisions / assumptions
- Every project here targets `netstandard2.0` or `net8.0(-windows)` and is an `OutputType Library`. Library `.dll.config` files are never read at runtime (only the host `Rhino.exe`/`Revit.exe` config is), so the net472-era binding redirects, `<supportedRuntime>` and `loadFromRemoteSources` were inert. They only emitted stale `.dll.config` files into `build/` and `%APPDATA%\SAM`.
- No `ConfigurationManager`/`AppSettings` use in the repo; deleted files held binding/runtime config only.

### Files changed
- `Grasshopper/SAM.Analytical.Grasshopper.IFC/app.config` (deleted)
- `SAM_IFC/SAM.Analytical.IFC/app.config` (deleted)

### Validation
- Before merge, full `BuildAlls_v4.bat` (Debug Restore;Clean;Rebuild of every repo, starting from an emptied `%APPDATA%\SAM`): exit 0, 0 errors. The redeployed `%APPDATA%\SAM` has no `SAM.*.dll.config`.
- CI on the PR: build + spdx pass.

### Issues / blockers
- None known for this cleanup.

### Next step
- None for this cleanup. Continue with the next planned task on `sow/2026-Q3`.
