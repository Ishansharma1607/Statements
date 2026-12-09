# Copilot Agent — Phase D: Validate Minimal Java Patch + Plan Isolated DB Baseline

## Situation
**Continue in this same Copilot Agent session that completed Phases A, B, and C. Do NOT start a new session or redo previous phases.** Only the original first Copilot session was deleted; this active session has already performed the Phase B review and Phase C Java-only correction. Use your existing conversation findings and current local working trees as context, verifying current code and status where needed. Phase C removed unsupported newly introduced eSales logging and retained newly needed Flex Customer and Portfolio incoming-message logging. Java checkout currently has only three modified source files, reportedly **190 added / 5 deleted lines**. DB checkout remains on an unrelated feature branch with four modified DB files, including a combined Cash SI and Portfolio migration that is **not safe to release or roll back as-is**. The older untracked compile log belongs to other work and must be preserved.

A recent Gradle invocation reportedly returned **BUILD SUCCESSFUL**; this alone does not establish which focused tests ran or passed. There are currently no Java test files in the modified-file list.

## Overall goal
Prove the remaining Java diff is minimal and tested, then create an evidence-based plan for a **Portfolio-only DB patch based on the independently owned/approved Cash SI changes**. No unapproved branch mutation, schema changes, or deployments.

### Stage 1 — Java diff and test audit (read-only first)
1. Inspect actual `git status --short`, `git diff --stat`, `git diff --check` and full current diff on the current branch.
2. Review **every** of the remaining Java additions/deletions, especially common logging helper, Oracle-array conversion, parameter registration, exception handling and log statements. Classify needed/new vs redundant or behavior-changing. Do not rewrite unrelated old code or reduce file count for its own sake.
3. Trace pre-existing Customer Account, Cash SI, eSales and Portfolio behavior; check only Flex and Portfolio *new* paths have new logging, and no double-log exists in the Customer Account route.
4. Confirm correct type/source/branch mapping from actual code, not a verbal summary. Check logging once per intended mapped branch and preservation of business persistence.
5. Identify and prevent any new logs of raw inbound JSON or full stored-procedure input maps containing customer/account/portfolio identifiers; make the smallest redaction-only correction if demonstrably needed.
6. Inspect exact Gradle command, task output, `TEST-*.xml` or equivalent test reports, number of tests executed, skipped or failed. **Do not call BUILD SUCCESSFUL a focused test pass if no targeted test was executed.** Check whether existing tests cover Flex, Portfolio, Oracle procedure output and byte-aware fragmentation.
7. Propose minimal focused tests (target existing test files where possible) for correct raw JSON forwarding, business keys, branch-specific logging count, correct Oracle parameter map and success/failure handling. If safe and local, add only needed tests after showing intended scope; otherwise present exact test patches for approval. Do not weaken or remove older assertions.
8. If current tooling is authenticated, run relevant focused test tasks. If authorization fails, report the exact failure; do not modify corporate build configuration or bypass access controls.

### Stage 2 — DB baseline/ownership investigation ONLY
1. In the DB working tree, inspect full `git status`, current branch/base, committed changes, all untracked items. The current branch belongs to another Jira: **do not commit or submit DB changes from it**.
2. Inspect existing Cash SI reference commit/merge objects and independently owned Cash SI migration. Determine whether approved target branch already contains Cash SI field/parameter or whether it remains a dependency not yet merged.
3. Compare exact current Portfolio-related DDL, package specification and body, insert mapping, release script and rollback script against the *proper Cash SI baseline* and against base main. Explicitly identify which hunks belong exclusively to Cash SI versus Portfolio and which are unrelated.
4. Explain a safe isolation strategy. Prefer a **separate clean Git worktree/branch** based on the authorized approved baseline, with just Portfolio-owned changes, **only after user approval**. Do not switch or reset the modified DB working tree; preserve it, including the old untracked compile log. Avoid manual copy of whole package files that could overwrite the approved baseline.
5. The Portfolio-only **release** must add only the Portfolio column (subject to current schema); the **rollback** must drop only that Portfolio-owned column. Never drop a Cash SI-owned column. Check migration sequencing and proper version with actual project conventions.
6. Ensure procedure parameter compatibility with every existing named/positional caller, plus Java declared order, and spec/body synchronization; do not assume optional trailing parameters are compatible if Java parameter registration/order differs.
7. Verify the portfolio business key type/length against the authoritative domain schema, and be explicit: converter may use a mnemonic fallback for existing persistence but **uniqueness of that fallback remains unproven**. Do not change the converter without owner approval.
8. Do not run DDL/DML, compile the package in DEV, execute live message processing, push or deploy. If read-only DEV metadata inspection is available and authorized, use it; otherwise mark verification pending.

### Stage 3 — Report and stop for approval
Return a concise report:
- Java: 3-file line-level necessity verdict; any new sensitive logs, legacy behavior changes or duplicate logging; exact targeted tests truly run/pass and remaining gaps.
- DB: ownership table for every file hunk, approved Cash SI baseline state, exact minimal Portfolio-only release/rollback plan and procedure contract; a safe worktree strategy that will not touch the unrelated current branch.
- Clear decision needed from developer/DB owner on Cash SI dependency and Portfolio key fallback.
- Proposed smallest patch to implement next, **no implementation of DB changes or Git branch/worktree operations yet**.

**Mandatory safety:** no stage, commit, push, PR, merge, rebase, reset, restore, stash, clean, branch/worktree creation or DEV database writes without explicit subsequent developer approval. Do not exfiltrate or publish internal source or customer information.
