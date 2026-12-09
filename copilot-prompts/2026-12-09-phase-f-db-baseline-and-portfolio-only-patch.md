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

Find a **source- and ownership-proven baseline** for the DB Portfolio change, and only then produce a minimal Portfolio-owned patch *in an isolated checkout* that does not touch or disrupt the existing unrelated DB working tree. Do not commit/push/PR/deploy. Do not perform unauthorized DEV database DDL/DML or package compilation.

### Gate 1 — determine authoritative Cash SI baseline

Use existing approved company repository access/local Git refs to inspect:
- the Cash SI reference DB implementation and its release and rollback scripts;
- whether it is merged into the **actual intended target branch**, not merely present as a local merge simulation or Git object;
- the target branch and current latest commit, where available;
- code ownership and expected migration order, as confirmed by DB owner/reviewer.

**A local PR head, merge ref, or merge simulation is NOT evidence of approval or deployment.** If merge status or approved target baseline is still unknown, **STOP before DB edits or branch/worktree creation** and report the exact information needed from Harsha/Ragul/DB owner. Show the concise question to ask and the precise Git ref you found. Avoid attempting to bypass corporate SSO.

### Gate 2 — plan exact minimal Portfolio delta

Only if Gate 1 is satisfied, compare the approved Cash SI baseline against the current problematic four-file working-tree diff.

The Portfolio-only patch should, if supported by the actual current schema and DB conventions:
1. Add only the Portfolio identifier column to the incoming static-message **header** DDL/migration (verify appropriate data type/length first).
2. Add only one trailing optional Portfolio identifier parameter to the existing incoming-static logging package specification and body, preserving the pre-existing Cash SI parameter and every older caller.
3. Extend the corresponding header INSERT column/value mapping **only** for Portfolio.
4. Add a release migration that adds **only** the new Portfolio column.
5. Add a rollback migration that drops **only** the Portfolio-owned column and never alters the independent Cash SI column or other existing changes.
6. Retain existing Cash SI source condition, package mapping and migration verbatim. Do not copy Cash SI ownership into the new Portfolio feature.
7. Respect actual branch/module/static type and existing source mapping; don't hardcode a DEV branch.

Check method-signature/parameter-order compatibility with the Java changes, both named and positional Oracle callers, and whether any Java `p_cash_si_id` binding is a justified compatibility dependency. Do not change Java unless a concrete contract mismatch is identified and reported for approval.

### Gate 3 — create isolated patch only when authorized

If and only if the developer has explicitly approved creating a new worktree/feature branch **and** the approved Cash SI target baseline is known, create an isolated clean worktree for Portfolio. Never use the unrelated DB feature branch for this Jira. Do not stash, reset, checkout over, restore, or clean existing local changes or delete the old compile log.

Apply the smallest Portfolio-only changes, without wholesale file copy from the mixed worktree. Diff against the approved baseline to prove that **no Cash SI-owned migration/rollback, unrelated DB changes, or old code has changed**.

If worktree/branch creation is not explicitly authorized yet, **only output the exact safe command sequence and planned file hunks; do not execute it**.

### Verification

- Verify package spec/body parameter type, order and defaults against the approved Cash SI package, not a guessed signature.
- Check the authoritative Portfolio identifier field and permitted column length; distinguish facts from assumptions. Keep mnemonic fallback uniqueness as a documented unresolved decision.
- Run read-only code analysis and `git diff --check`.
- Use DEV only for **authorized read-only metadata queries** if accessible; no schema change, package compilation, inserts, updates, live incoming-message processing, or production actions without explicit approval.
- No claims of Oracle compile success or live end-to-end tests unless actually run.

### Output (concise)

1. **Gate 1:** approved Cash SI target baseline? Exact branch/commit/evidence, or BLOCKED and short message to DB owner.
2. **Gate 2:** exact Portfolio-only file changes, preserving Cash SI and pre-existing behavior; safe rollback.
3. **Gate 3:** isolated patch implemented or not, and why; list file paths and diffs if implemented.
4. **Tests:** exact checks run, and what is still unverified.
5. **Git:** exact status in Java and both DB checkouts; no unapproved commit/push/branch changes.
6. Only high-impact questions needed before final review.

**Do not start another multi-round Java cleanup. Existing six Java files and 125 passing focused tests are the baseline to preserve.**
