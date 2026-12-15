# Copilot Agent — FINAL EXECUTION: Finish the Two Standalone Change Sets

**Continue in the CURRENT Copilot Agent session that completed the preceding phases. Do not restart analysis, create another planning phase, or regenerate implementation from scratch.**

**User decision: finish this work now. You are authorized to perform the final review, stage only approved files, make local commits, push feature branches to the authorized CORPORATE Git remote and open DRAFT pull requests if permissions allow.** You are **NOT** authorized to merge a PR, deploy, change DEV/production DB schema, run DDL/DML, bypass access controls, or alter the pending colleague-owned Cash SI PR. Do not push source to personal/public GitHub.

## Already established; don't repeat unnecessarily

Two NEW standalone, independent local worktrees were created from freshly fetched main:

- Java: feature branch for **Customer/Flex + Portfolio incoming-static logging**, with six expected changes (four Java production files and two focused test files).
- DB: separate feature branch for **Portfolio-only schema + stored-procedure + release/rollback**, with exactly four expected DB files.
- Both were designed for **our PRs to merge first**. They contain no pending Cash SI incoming-static column/parameter/deployment code.
- Fresh targeted Java execution reported **125 tests passed, 0 failures/skips**, including new source/type/JSON/branch/parameter tests using mocked Oracle boundaries.
- Existing customer-account/eSales behavior was preserved; sensitive input-map and raw segment logging was removed.
- The new standalone DB signature ends with the optional message timestamp and then optional Portfolio identifier. The standalone Java binding matches it. **No Cash SI parameter slot is present in either standalone first-merge change set.**
- Several older/dirty worktrees and a colleague's pending Cash SI code exist; leave all of them untouched.

## 0. REQUIRED — rename/create feature branches using our actual Jira naming convention

**Before staging or committing, inspect a few EXISTING feature branches in EACH corporate repository** (`git branch -r` / `git ls-remote --heads origin`) and follow the established naming format. Use our actual assigned Jira IDs:
- **Customer Jira:** `C166472-44789`
- **Portfolio Jira:** `C166472-44787`

For the combined **Java** Customer/Flex + Portfolio change, use **either one Jira** as the branch prefix, since one Java change set handles both; prefer `C166472-44787` or `C166472-44789` depending on the repo's established precedent, and mention **both** Jira IDs in the eventual PR title/description. Example candidate only: `feature/C166472-44787-customer-portfolio-incoming-static`.

For the **DB** Portfolio change, use `C166472-44787` as its branch prefix. Example candidate only: `feature/C166472-44787-portfolio-incoming-static-db`.

**Do not blindly use these examples** if the corporate branch convention uses a different pattern; determine the pattern from actual remote branches first. Do not reuse a Jira ID belonging to an unrelated task.

The current standalone worktrees already contain correct unstaged work on descriptive branches. **Preserve those exact edits.** If possible, safely rename each existing local feature branch *in place* (e.g. `git branch -m <new-name>` while on that branch) after checking the new name does not already exist locally or remotely. If a rename is unsuitable, create an isolated Jira-named branch while preserving all existing edits, after inspecting status and confirming no loss. Do NOT start a second implementation, create duplicate patch files, wipe/reset/clean, overwrite a remote branch, or inadvertently switch the unrelated dirty DB checkout. Verify current branch name, HEAD and working-tree diff after any rename.

Push **only** the new Jira-convention branch names; PRs should use those names. Do not push the old descriptive worktree branch names unless absolutely required and explained.

## 1. Five-minute final preflight, not another redesign

In ONLY the two intended standalone worktrees:
1. Check current Jira-convention branch (after safe rename), base, `git status --short`, `git diff --stat`, `git diff --check`, `git diff`, `git worktree list`.
2. Run `git fetch origin main` in each repository. Compare with each feature base. If main has advanced, inspect overlap; integrate carefully **without wiping unstaged edits**. You may commit the current feature changes first and then rebase the isolated feature branch onto latest main, **only after verifying the exact diff and that no foreign changes are introduced**. Never use hard reset or clean. If there is a nontrivial conflict, stop that repository and report the precise conflict rather than invent a resolution.
3. Verify source/DB alignment: header column, PL/SQL package spec/body declaration and insert mapping, Java declared SQL parameter order/map, source/type, branch mapping, and single logging boundary. Check rollback drops only the feature-owned Portfolio column. Confirm no inherited Cash SI code is included.
4. Keep `VARCHAR2(12)` and existing mnemonic fallback as implemented; **do not rewrite the converter**. State that business confirmation is pending in PR descriptions.
5. Verify the latest Java tests truly ran and passed; run the focused test command again if new code or base changed. Inspect fresh XML counts. Run static SQL/contract checks, `git diff --check` both repos. Do not call mocked tests a live Oracle success.
6. If a genuine critical bug is discovered, make only the smallest proven fix, retest and document it. Otherwise leave the implementation alone.

## 2. COMMIT and PUSH the correct standalone changes

**Java Jira-named feature branch:** stage ONLY the six existing relevant source/test files; review the staged diff; commit a concise message covering the two related incoming-static Jira tasks. Push that feature branch to the existing authorized corporate `origin`.

**DB Portfolio Jira-named feature branch:** stage ONLY the four Portfolio-owned files (table DDL, package, release migration, rollback migration); review the staged diff against latest intended main and confirm no Cash SI changes; commit a concise Portfolio DB message. Push to authorized corporate `origin`.

Do not stage any evidence output, local patches, old compile logs, secrets, unrelated files, or original dirty worktree files. Do not delete any old branch/worktree or modify anyone else's pending PR.

## 3. CREATE TWO DRAFT PRs against current main

If the corporate host/API/CLI and your permissions permit, create:
1. One **DRAFT Java PR** for Customer/Flex + Portfolio incoming static logging; reference both associated Jiras.
2. One **DRAFT DB PR** for the standalone Portfolio-only column/procedure/release/rollback; reference its associated Jira and cross-link the Java PR.

Both must target the authorized repository's `main` and show ONLY our changes, **not the pending Cash SI PR's commits**.

PR descriptions should be short but reviewable:
- What changed and why, by Jira;
- Main implementation and deployment/rollback files;
- Actual test command + passed counts and mocked Oracle boundary;
- Explicit pending Oracle DEV package compile and live integration testing;
- Remaining reviewer decisions on Portfolio code width and mnemonic fallback;
- **Future Cash SI integration warning**: its Java stored-procedure declaration omits the existing timestamp slot, and Cash SI's DB parameter must not later be inserted *before* the first-merged Portfolio optional parameter because Java JDBC binding is positional. The pending Cash SI owner plans to incorporate our changes. Ask the reviewer to coordinate append-order/compatibility before that PR is merged.
- Clarify neither PR is approved, merged, or deployed.

If the corporate auth/SSO prevents draft PR creation, still finish the safe local commits and authorized pushes if possible. Then print exact branch URLs/commit SHAs plus the precise blocker; NEVER claim a PR exists without URL verification. If pushes fail, retain local commits safely and report the error.

## 4. Final output ONLY — no more phases

Return concisely:
- Java Jira ID(s), branch name, commit SHA, push status, draft PR URL (if created).
- DB Jira ID, branch name, commit SHA, push status, draft PR URL (if created).
- Actual latest base checks and 125-test suite outcome, whether rerun.
- Remaining mandatory review/Oracle verification and future Cash SI argument-order warning.
- Confirmation no original dirty worktrees, unrelated files or pending colleague PRs were changed.
- **No merge, deployment or DB mutation performed.**

**Do the work now. Do not ask me to approve staging, committing, pushing or opening the two draft PRs again: this prompt grants that authorization.** Do not interpret this as permission to merge or deploy.
