# Copilot Agent — Phase H: Final Cross-Repository Readiness Review (No Rewrite)

**Continue in the SAME active Copilot session that completed Phases B through G.** Phase G already made the minimal Portfolio DB changes in a new isolated worktree based on the current open prerequisite Cash SI PR head. Do **not** recreate or reimplement anything.

## Established state to preserve

- Java: the completed Customer/Flex and Portfolio incoming-static logging implementation, with existing customer-account and eSales behavior unchanged; four modified source files plus two modified test files; **125 focused tests passed**. Source and security corrections from prior phases must remain intact.
- DB: a NEW Portfolio-only feature branch/worktree stacked on the actual current Cash SI DB PR head; exactly **four modified DB files**, consisting of header DDL, package, release migration and rollback migration. The incremental diff contains **only Portfolio-owned changes**; the independently owned Cash SI changes are inherited from the prerequisite PR and must be preserved.
- Older unrelated dirty DB feature checkout and untracked compile log must not be touched. The clean main-based Portfolio worktree must also remain unchanged.
- No work has been staged, committed, pushed, submitted or deployed.

## Required review — evidence only first

1. In the current Java working copy and new stacked DB worktree, inspect the exact status and full `git diff`. Record the exact PR-head baseline in DB. Verify there are no unanticipated local modifications.
2. Verify the **stored-procedure contract** across repositories: package specification, body, incoming header INSERT columns and values, Java parameter declarations/bindings and Oracle array contract. Check both new source flows, correct identifiers, external branch mapping, parameter direction/order, optional defaults, success/error handling and compatibility with older calls.
3. Compare the pending Java Cash SI reference changes to our current Java diff. Identify any overlapping edits, duplicate constants, likely merge conflicts or missing shared changes. **A successful Java build on current main does not prove that merging the pending Java PR later will be conflict-free.** Do not merge or cherry-pick another person's unapproved work.
4. Compare the DB incremental diff strictly against the **Cash SI PR head**, not against unrelated main; ensure release adds only Portfolio, rollback removes only Portfolio, and package spec/body/header types agree. Review deployment helper convention and rollback ownership. The existing parent PR's Cash SI rollback belongs to the parent PR, not to the Portfolio incremental delta.
5. Check whether the new Portfolio column length is consistent with authoritative local schema and inbound domain. State the remaining owner approval clearly, without asserting unproven uniqueness for the existing mnemonic fallback.
6. Read existing testing artifacts from the current active session and fresh XML reports to confirm the **125 tests actually ran**; inspect new assertions and whether Oracle procedure binding is mocked. No need to rerun broad tests unless a concrete change or stale report justifies it.
7. Review any new logging/diagnostics for sensitive input, and check no pre-existing eSales or customer-account processing was rewritten.

## Allowed actions

- Read-only Git, code, test report, and metadata inspection; `git diff --check` in both working copies.
- Read-only DEV metadata queries **if already authorized and available**, without outputting real customer records.
- If you discover a genuine bug or mismatch, **show exact evidence and the smallest proposed patch first**. Do not edit production code in this phase without user review.
- Do not change Git branches, worktrees, staging, commits, remote refs or migrations. No DB DDL/DML, package compilation, deployments, live processing or Git pushes without specific approval.

## Final concise readiness report

- **Java:** implementation and passing test evidence, any pending Cash SI Java PR integration/overlap.
- **DB:** precise stacked base, 4-file Portfolio-only delta, stored-procedure alignment, release and rollback safety.
- **Blockers:** pending prerequisite PR merge/approval, independent business-key sign-off, unavailable live Oracle compile/integration test.
- **Decision:** READY FOR REVIEW, NEEDS MINIMAL FIX, or BLOCKED; say exactly why.
- **Next exact workflow:** how to keep the eventual Portfolio PR stacked on the prerequisite and later rebase onto main after prerequisite merges, **without performing those actions now**.

Avoid a new multi-phase implementation cycle. The objective is to determine whether these existing minimal changes are suitable to submit for review and identify only the essential remaining integration steps.
