# Copilot Agent — FINAL EXECUTION: Finish the Two Standalone Change Sets

**Continue in the CURRENT Copilot Agent session that completed the preceding phases. Do not restart analysis, create another planning phase, or regenerate implementation from scratch.**

**User decision: finish this work now. You are authorized to perform the final review, stage only approved files, make local commits, push feature branches to the authorized CORPORATE Git remote and open DRAFT pull requests if permissions allow.** You are **NOT** authorized to merge a PR, deploy to production/UAT, mutate production data/schema, bypass access controls, or alter the pending colleague-owned Cash SI PR. **You ARE explicitly authorized to connect to the authorized DEV Oracle database using the installed/approved database skill or existing approved connection, perform read-only verification, compile and test the affected package in DEV, and perform narrowly necessary additive DEV schema setup for that testing only when the safeguards in Section 1A are met.** Do not push source to personal/public GitHub.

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
4. Keep `VARCHAR2(12)` and existing mnemonic fallback as implemented; **do not rewrite the converter**. Verify the observed domain/schema length using DEV metadata and available sanitized fixtures. `FirmAccount.PortfolioCode` is the primary incoming key; existing `Mnemonic` fallback is inherited. Flag any actual >12-character source values or missing uniqueness evidence, rather than treating the review note as a reason to halt compilation.
5. Verify the latest Java tests truly ran and passed; run the focused test command again if new code or base changed. Inspect fresh XML counts. Run static SQL/contract checks, `git diff --check` both repos. **Then execute the authorized DEV validation in Section 1A; do not call mocked tests a live Oracle success.**
6. If a genuine critical bug is discovered, make only the smallest proven fix, retest and document it. Otherwise leave the implementation alone.

## 1A. USER-AUTHORIZED DEV ORACLE CONNECTION, COMPILATION, AND TESTING — DO THIS NOW

The user specifically grants permission to perform DEV compilation/testing. **Use an installed and approved Copilot database/Oracle skill if available**: discover the skill/instructions in your own development environment, read its connection procedure and use the preconfigured authorized DEV connection. If the skill does not exist, use an existing approved DEV connection in the IDE or an approved SQLcl/SQL Developer/sqlplus setup. Do not invent a tool command or ask for credentials in chat; do not retrieve or publish secrets. State which approved route was actually used.

### First verify the target is really DEV and identify coexistence risks

- Inspect current connection identity using read-only SQL such as `SELECT SYS_CONTEXT('USERENV','DB_NAME'), SYS_CONTEXT('USERENV','CURRENT_SCHEMA'), SYS_CONTEXT('USERENV','SESSION_USER') FROM dual`, and relevant `ALL_TAB_COLUMNS`/`ALL_ARGUMENTS`/`ALL_OBJECTS` metadata. Do not print hostnames, passwords, wallet files, connection strings or customer records.
- Confirm that the intended `QLM_OWNER` DEV schema is authorized; do not change or test in UAT or production.
- Inspect `QLM_INCOMING_STATIC_MSG` column existence/type; inspect the **actually deployed** incoming-static package parameter order, spec/body modification state, and whether DEV already contains Cash SI or another team's unmerged edits. **The Git main baseline is NOT proof of what DEV currently runs.**
- Before compiling an updated spec/body, compare DEV's package contract with the standalone first-merge source. **Do not replace an existing DEV package containing Cash SI or unrelated newer code with our older standalone version**: it could silently undo another developer's shared DEV work. In that case, validate in an authorized isolated schema or coordinate a safe non-destructive integration test, and report the exact blocker if neither option is available.
- Run the read-only Portfolio source/schema-length checks and, if possible, verify against sanitized test data. State the observed actual database column maximum; don't silently change application behavior.

### Authorized limited execution, only when isolated and safe

- Prefer a dedicated DEV test schema or an explicit safely isolated DEV integration environment matching the target base. If the necessary column is missing and the environment is verified suitable, the user authorizes **only the needed additive DEV DDL** (for example adding `PORTFOLIO_CODE VARCHAR2(12)` where absent) as a prerequisite to compiling this Portfolio package. Check existence first; no duplicate column or unsafe recreation. Oracle DDL may implicitly commit; do not execute the full deployment V006 or rollback scripts as a shortcut.
- Compile the **exact affected incoming-static package specification and body** matching the standalone Java/DB first-merge signature (with Portfolio trailing after timestamp), only where doing so will not overwrite another engineer's DEV changes. Follow the approved database skill's compilation steps, or the established project DEV compile procedure. Check `USER_ERRORS`/`ALL_ERRORS`, `ALL_OBJECTS` status and actual PL/SQL compile diagnostics. Record counts, codes and whether spec and body are VALID; do not substitute an old compile log.
- When authorized test infrastructure exists, exercise a **synthetic, sanitized incoming Portfolio or Flex payload** in a transactionally safe test context, verify header/detail rows, source/type/business key/branch, and procedure flags; avoid touching real customer/account data. Do not trigger real MQ or downstream routes. Never assume that an Oracle package call can always be rolled back if it commits internally. If safe isolated integration execution isn't available, report package compilation and schema verification separately and skip data-writing integration tests.
- Do not drop columns, delete or alter other developers' records, run rollback scripts, change privileges, replace unrelated packages, deploy UAT/production, or use any unapproved connection.
- If DEV access/skills fail or the database state conflicts with the intended standalone contract, **record the exact obstacle and continue final Git review and draft PR submission** rather than falsely claiming that DEV compilation passed. Include the issue in draft PR descriptions.

After these checks, record: connected DEV database alias (non-secret), current package argument order, column checks, any DEV-only DDL carried out, spec/body compilation result and error diagnostics, and whether a truly isolated persistence test was executed.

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
- Exact DEV Oracle connection verification, package compilation, error checks, and any permitted isolated integration test results; clearly mark anything not run;
- Remaining reviewer decisions on Portfolio code width and mnemonic fallback;
- **Future Cash SI integration warning**: its Java stored-procedure declaration omits the existing timestamp slot, and Cash SI's DB parameter must not later be inserted *before* the first-merged Portfolio optional parameter because Java JDBC binding is positional. The pending Cash SI owner plans to incorporate our changes. Ask the reviewer to coordinate append-order/compatibility before that PR is merged.
- Clarify neither PR is approved, merged, or deployed.

If the corporate auth/SSO prevents draft PR creation, still finish the safe local commits and authorized pushes if possible. Then print exact branch URLs/commit SHAs plus the precise blocker; NEVER claim a PR exists without URL verification. If pushes fail, retain local commits safely and report the error.

## 4. Final output ONLY — no more phases

Return concisely:
- Java Jira ID(s), branch name, commit SHA, push status, draft PR URL (if created).
- DB Jira ID, branch name, commit SHA, push status, draft PR URL (if created).
- Actual latest base checks and 125-test suite outcome, whether rerun.
- DEV compilation/test outcome (database/schema alias, no secret details), remaining live-integration gaps, business-key confirmation, and future Cash SI argument-order warning.
- Confirmation no original dirty worktrees, unrelated files or pending colleague PRs were changed.
- **No production/UAT deployment, PR merge, or non-test data mutation performed.** Disclose any narrowly authorized DEV-only additive DDL/package compilation and its results, or the safety reason it was skipped.

**Do the work now. Do not ask me to approve staging, committing, pushing or opening the two draft PRs again: this prompt grants that authorization.** Do not interpret this as permission to merge or deploy.
