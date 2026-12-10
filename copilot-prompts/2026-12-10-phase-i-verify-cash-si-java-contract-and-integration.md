# Copilot Agent — Phase I: Verify Cash SI Contract + Produce a Separate Code-Review Evidence File

**Continue in the SAME Copilot session that completed Phases B–H.** This is not a new implementation cycle. Our Customer/Flex + Portfolio Java patch and Portfolio-only DB patch are already built and code-reviewed; 125 focused Java tests previously passed. The existing DB Portfolio worktree is stacked on the pending Cash SI DB PR head. No commits, pushes, deployments, or live Oracle changes have been authorized.

## Objective

Resolve whether the pending Cash SI Java implementation actually has an Oracle stored-procedure **parameter-order defect**, then establish the smallest safe integration plan. The Cash SI PR is owned by another developer, so do not silently modify their branch or treat an unreviewed local change as authoritative.

## Evidence to verify in code, not assumption

The stacked DB procedure contract currently has the trailing ordering:

1. existing customer/account parameters,
2. message timestamp,
3. optional Cash SI identifier,
4. optional Portfolio code.

The pending Cash SI Java PR reportedly declares the Cash SI identifier immediately after customer account, **omitting a timestamp declaration before it**. That would be a positional mismatch *if* this actual Java caller relies on positional parameter registration. The report alone does not establish a runtime bug: inspect actual Spring JDBC class, declared parameter order, call invocation and named-vs-positional binding behavior before concluding.

Java Cash SI integration also touches shared DAO and constants. Our current code adds the identifier constant, whereas the pending Cash SI PR also owns it. The final merged code must contain exactly one declaration; it must retain Cash SI's own constant and logger, plus our new Customer/Flex + Portfolio paths, without duplicate logging or legacy changes.

## Phase 1 — evidence-only contract review

- Check Git statuses for the current Java checkout, the original dirty DB checkout, the clean main-based DB worktree and the stacked Portfolio DB worktree. Preserve all edits and untracked logs.
- Inspect the exact pending Java Cash SI PR branch/head and current `origin/main` ancestry. Fetch read-only remote changes only if authorized access is already available; do not assume review merge objects represent a merged or approved PR.
- Inspect the Java stored-procedure subclass or equivalent SQL call construction: exact declared SQL parameters, registration order, metadata lookup, Java maps, optional omission rules and `super.execute()` implementation. Inspect both existing Customer Account and new Cash SI call sites.
- Compare line-by-line with the DB package spec/body **from the stacked Portfolio DB worktree**, distinguishing pre-existing params, Cash SI params and Portfolio params.
- State **PROVEN POSITIONAL MISMATCH**, **NO ISSUE (NAMED BINDING)**, or **UNRESOLVED**, with file/method and line evidence. Do not label this a definite bug merely from declaration order.
- Verify that older Customer Account callers remain backwards compatible and there is no unnecessary logging of input maps or sensitive payloads introduced by our changes.

## Phase 2 — isolate the smallest integration solution

- Determine exact overlap between our six-file Java working-tree patch and the pending Java Cash SI PR.
- Provide minimal merge-resolution decisions: single identifier constant, preserve Cash SI-specific constant, preserve Cash SI DAO implementation, preserve our Flex/Portfolio logging, preserve original customer-account/eSales behavior and six-file changes.
- If a proven Cash SI parameter-order issue exists, identify the minimal correction and recommend owner/reviewer approval; **do not directly edit the pending author's PR**.
- Identify if any of *our own* Java bindings need changes after Cash SI integration; if so show exact tiny proposed diff before editing.
- Show how to perform a safe future integration in a NEW clean, isolated Java worktree without overwriting the current unstaged patch. **Do not create the worktree or merge/cherry-pick any branch in this phase** unless user separately approves.

## Phase 3 — verify known tests and remaining blockers

- Confirm existing test reports support **125 tests passing** for our current Java working copy. Do not conflate this with tests against combined pending Cash SI Java PR.
- Suggest focused integration tests specific to Cash SI + Customer/Flex + Portfolio only, including declaration-order, correct source/type, accurate bindings and previous callers.
- DB has not been compiled or deployed; Portfolio column width and mnemonic fallback uniqueness are still awaiting domain confirmation.
- The pending DB PR is not on `main`; keep Portfolio stacked on its pending head for review until it merges.

## Mandatory separate code-review evidence file (NEW REQUIREMENT)

For independent review, I need the **actual existing code changes and their context**, not only another verbal summary. Create a **local Markdown evidence file** named `phase-i-cross-repo-code-review.md` in an appropriate **ignored/local-only review-output directory outside the tracked source trees**, or use a path already dedicated to local reports. This is a file in my authorized corporate development environment; **do not upload/publish it to GitHub, my personal Statements repository, external sites, or a connected application**. Do not stage/commit it. Ensure it does not accidentally appear as a tracked source modification.

Make this evidence file detailed and self-contained:

1. **Provenance:** current Java and DB repository path/branch/HEAD/base SHA, working-tree status, pending Cash SI Java and DB PR source-head SHAs, the exact Portfolio stacked DB base and which diff command each section corresponds to. Label unmerged parent PR code clearly.
2. **Complete modified-file inventory:** list ALL current Java source and test changes (currently six files); the Portfolio-only DB changes (four DB files) **relative to the actual Cash SI PR head**; and any old/unrelated DB changes **only as metadata**, not as part of this feature. Distinguish original code, newly added code and reference PR code.
3. **Actual unified diffs:** include full unified patches (not truncated excerpts) for the six-file Java working-tree diff against its correct HEAD and the four-file **Portfolio-only** DB worktree diff against Cash SI PR-head baseline. Include the original and modified method names with enough context to review behavior. If output is extremely large, place full patches in companion local `.patch` files and link their exact local paths prominently from the Markdown index; no truncation or fabricated contents. Preserve all worktrees unchanged.
4. **Cash SI comparison:** include the relevant Cash SI Java PR diff excerpts and the **specific exact parameter-registration and package-signature code excerpts** needed to determine named vs positional binding. Do not copy an entire unrelated proprietary project or customer data into the report.
5. **End-to-end source mapping:** Java JSON ingress → DTO/business key → target DAO method → Oracle array / stored procedure declaration → exact param names and order → DB package spec/body → header INSERT → release/rollback. Provide a small cross-repository table, **supported with file paths and line numbers**, including both Flex Customer and Portfolio and the existing customer-account path for regression.
6. **Exact suspected problem:** cite source lines for Cash SI's declaration order and the DB signature order; determine whether actual JDBC execution binds by name or position. Make clear whether this is a proven bug, a merge-risk, or merely a false alarm.
7. **Minimality and security:** for each changed source file state why the changed hunks are needed, what legacy code is preserved, any sensitive diagnostic logging introduced or removed, and any overlap with the Cash SI reference.
8. **Test evidence:** exact command(s), fresh report paths, counts, and what is mocked versus what is end-to-end. Do not dump raw customer payloads or secrets.
9. **Blockers and recommendations:** specific owner decisions, smallest proposed merge resolution (if any), and remaining DB compile/DEV constraints.

Create these files with safe read-only diff extraction / local file writing; **do not edit production Java, PL/SQL, migration, or test source**. Do not include real account details, credentials, complete production payloads, internal access tokens, or sensitive runtime logs. The artifact must remain local in the corporate environment.

### Copilot response in chat — BOTH outputs required

After creating the evidence file, **continue giving your usual normal Phase I findings in the Copilot chat**, not just a link. Include:
- The exact local review-file path (and patch-file paths if any), a file size or line count, and whether any sections are missing.
- The short Cash SI parameter-order verdict with code-based rationale.
- Shared-file integration conflicts and the smallest safe recommended resolutions.
- Test result/count and remaining blockers.
- A short **sanitized handoff summary** suitable for discussion here without publishing internal source.

If Copilot supports attaching the local Markdown file to its chat response, attach that **within the authorized work environment** as well; otherwise give the precise path. **Do not paste the entire unified diff into Copilot chat** unless I explicitly request it. The separate file is the durable evidence; the normal response remains concise.

**Do not assert that ChatGPT or any external reviewer can access local filesystem paths automatically.** I can review the file in the authorized environment and choose what is permitted to share.

## Final deliverable

Return a **short, code-grounded decision**:
1. Is the alleged Java Cash SI procedure-order discrepancy real? Why, with exact binding mechanism.
2. What are the minimal shared-file conflict resolutions?
3. What can be validated locally now versus what requires Cash SI owner/DB owner/Ragul?
4. The exact next safe development action (no broad refactor).
5. Confirm zero original local changes lost, and no unapproved Git writes or DB mutations.

**This phase is investigation/recommendation only. No code edits, commits, pushes, PRs, deployments, Git branch/worktree mutations, DEV DDL/DML or live processing.**
