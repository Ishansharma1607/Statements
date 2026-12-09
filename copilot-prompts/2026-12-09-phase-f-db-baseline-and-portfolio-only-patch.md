# Copilot Agent — Phase F: Resolve Cash SI Dependency and Prepare Portfolio-only DB Patch

**Continue in the SAME current Copilot Agent session that completed Phases B, C, D, and E. Do not restart, reimplement, or reopen decisions already settled except to verify current source.**

## Current verified handoff

Phase E added focused tests only. The Java working tree now contains four modified production source files and two modified test files, all unstaged. A fresh test run reported **125 passing tests** (34 message-processor, 81 DAO, 10 utility), with zero failures, errors or skips. New tests exercise Flex and Portfolio logging paths via mocks, confirm exact payload forwarding, correct source/type/business-key inputs, and no double-logging on the existing customer-account flow. This is NOT live Oracle or deployment verification.

Customer:
- The new Flex/PMM customer logging path is in scope.
- The existing customer-account route logs independently and must remain untouched.
- The earlier agent's unnecessary eSales incoming-static path was removed; do not restore it.
Portfolio:
- Keep the existing portfolio-code extraction behavior; mnemonic fallback uniqueness has not been established.
- Keep raw JSON forwarding and logging only at the existing branch-mapped boundary.
Security:
- The new logger's full input/output-map logging and the fragmenter's raw payload diagnostic were removed. Do not reintroduce them.

The DB checkout is **on a feature branch for an unrelated Jira**, with four uncommitted DB files and a pre-existing untracked DEV compile log. Its current combined change incorporates Cash SI-owned column/parameter/migrations plus Portfolio changes. The rollback dangerously drops both columns. **Do not reuse or submit it as-is.**

## Goal of this phase

**Explicit approval from me: fetch the latest DB remote main and create a NEW local Portfolio DB feature branch based on that fetched main, using a separate clean Git worktree. Then inspect its actual schema and, if the Cash SI dependency is resolved in that baseline, implement the minimal Portfolio-only DB changes there.** Do not disturb the unrelated modified DB checkout. No commit, push, PR, deployment or DEV database mutation.

### Step 1 — fetch latest main and CREATE the local branch/worktree (authorized now)

First show the original DB checkout's `git status --short` and branch. Its uncommitted mixed changes and unrelated untracked compile log MUST remain exactly as they are.

You have my **explicit permission to fetch and create a local branch/worktree for this Jira**. From the DB repository:
```sh
git fetch origin main
git rev-parse origin/main
git worktree list
git branch --list feature/C166472-44787-portfolio-incoming-static-db
```
If the proposed branch or target worktree path already exists, inspect it; **choose a clearly unique safe name/path**, rather than overwriting or deleting anything.

Then create a **separate clean checkout** based directly on the **newly fetched** `origin/main`, e.g.:
```sh
git worktree add -b feature/C166472-44787-portfolio-incoming-static-db ../qfxlm-db-portfolio-incoming-static origin/main
```
Inside this new worktree, verify the new branch tracks/starts at the fetched main commit:
```sh
git status --short
git branch -vv
git rev-parse HEAD
git rev-parse origin/main
```
This is the safe equivalent of starting from the latest pulled main; **do not run `git pull` or `git checkout main` inside the unrelated dirty DB checkout**. If `git fetch origin main` fails due to company access, do NOT claim the branch uses the latest main, and do not create it from stale refs without informing me.

### Step 2 — determine Cash SI baseline from the freshly fetched main

Inspect the **new** worktree's actual code and migration history. Check whether Cash SI's column, parameter, insert mapping and migration are already present in `origin/main` and how they relate to local reference commit and PR #4362. A PR head, local merge simulation, or commit object is **not** proof of merger.

- If Cash SI is already incorporated into fetched `origin/main`, proceed to the minimal Portfolio-only DB patch (Step 3).
- If Cash SI is NOT yet on fetched `origin/main`, **keep the freshly created branch/worktree clean** and report the dependency plus a precise question for Harsha/Ragul/DB owner. Do not cherry-pick, merge, independently recreate Cash SI's DB changes, or invent a joint rollout. Wait for the approved dependency resolution before changing DB files.

### Step 3 — implement minimal Portfolio delta ONLY if Cash SI is present in latest main

Only after Step 2 confirms the fetched main contains the approved Cash SI contract, inspect the current mixed four-file diff as a reference **without copying it wholesale**, then implement only Portfolio-owned changes in the NEW worktree.

The Portfolio-only patch should, if supported by the actual current schema and DB conventions:
1. Add only the Portfolio identifier column to the incoming static-message **header** DDL/migration (verify appropriate data type/length first).
2. Add only one trailing optional Portfolio identifier parameter to the existing incoming-static logging package specification and body, preserving the pre-existing Cash SI parameter and every older caller.
3. Extend the corresponding header INSERT column/value mapping **only** for Portfolio.
4. Add a release migration that adds **only** the new Portfolio column.
5. Add a rollback migration that drops **only** the Portfolio-owned column and never alters the independent Cash SI column or other existing changes.
6. Retain existing Cash SI source condition, package mapping and migration verbatim. Do not copy Cash SI ownership into the new Portfolio feature.
7. Respect actual branch/module/static type and existing source mapping; don't hardcode a DEV branch.

Check method-signature/parameter-order compatibility with the Java changes, both named and positional Oracle callers, and whether any Java `p_cash_si_id` binding is a justified compatibility dependency. Do not change Java unless a concrete contract mismatch is identified and reported for approval.

### Step 4 — isolate and verify DB edits (authorized locally, not for deployment)

The permission to create a branch and make local DB source edits is now granted **only in the new clean Portfolio worktree** and **only when the Cash SI dependency is satisfied**. Do not modify the unrelated checkout, its pre-existing four-file diff, or its untracked log.

Diff the resulting Portfolio worktree against its fetched `origin/main` base. Verify that the only changed DB files/hunks are the necessary Portfolio header DDL, package spec/body and correctly scoped release/rollback migration. In particular, rollback must NEVER remove `CASH_SI_ID` or change any Cash SI-owned behavior. Do not introduce unrelated formatting edits. **Do not stage, commit, push, create PR, or deploy** without my later permission.

### Verification

- Verify package spec/body parameter type, order and defaults against the approved Cash SI package, not a guessed signature.
- Check the authoritative Portfolio identifier field and permitted column length; distinguish facts from assumptions. Keep mnemonic fallback uniqueness as a documented unresolved decision.
- Run read-only code analysis and `git diff --check`.
- Use DEV only for **authorized read-only metadata queries** if accessible; no schema change, package compilation, inserts, updates, live incoming-message processing, or production actions without explicit approval.
- No claims of Oracle compile success or live end-to-end tests unless actually run.

### Output (concise)

1. **Branch:** exact fetched `origin/main` SHA; new local feature branch name and worktree path, or clear fetch failure.
2. **Cash SI dependency:** present in fetched main or BLOCKED, with file/commit evidence and precise question to DB owner.
3. **Portfolio-only patch:** exact files/hunks implemented in isolated worktree (only if dependency satisfied); safe rollback and source-proof of procedure compatibility, or clear reason why no DB edits were made.
4. **Tests:** exact checks run, and what is still unverified.
5. **Git:** exact status in Java, original dirty DB checkout and new clean Portfolio DB worktree; confirm no commit/push and original work preserved.
6. Only high-impact questions needed before final review.

**Do not start another multi-round Java cleanup. Existing six Java files and 125 passing focused tests are the baseline to preserve.**
