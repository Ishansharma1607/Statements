# Copilot Agent — Phase J: Prepare OUR Portfolio + Customer Changes for First Merge, Independently of Pending Cash SI

**Continue in the SAME Copilot Agent session that completed the earlier investigation, implementation, tests and integration review.** Only the original initial session was deleted; the currently active session retains those findings. Do not restart the implementation, re-create features, or refactor unrelated code.

## New team direction and desired outcome

The owner of the pending Cash SI work has said **our PR can be merged first**, and they intend to pull our changes into their PR afterward. They have also acknowledged the reported Cash SI Java procedure-argument ordering concern and will review it.

**Important distinction:** This is a proposed integration order, **not** confirmation that our PR is approved or that either change has merged.

We need:
1. A **clean standalone Customer/Flex + Portfolio Java change set** based on the latest intended `main`, suitable for an independent first PR.
2. A **clean standalone Portfolio-only DB change set** based on the latest intended DB `main`, suitable for an independent first PR.
3. Stable Oracle procedure argument positions so a *later* Cash SI PR cannot silently change the behavior of our merged Java binary.
4. Retain old Customer Account, eSales, Portfolio persistence and all unrelated legacy behavior.
5. Preserve **every existing checkout, original uncommitted change and untracked file** while preparing these independent branches.

**No automatic push, PR creation, remote merge, DB execution/deployment, or work against somebody else's pending PR.** Local branch/worktree creation and local source edits needed for this isolation are authorized; stop for my review before staging or committing.

## Starting situation (verify, don't assume)

- Java development checkout has six unstaged files for our Customer/Flex + Portfolio work: four production source files and two tests. Previous fresh focused suite: **125 tests passing**, but after changing the DB contract our parameter-order tests must be updated and rerun.
- An older, unrelated DB checkout is dirty and contains an old untracked compile log. Do not touch it.
- A prior clean Portfolio DB worktree exists from a previous `main` commit. Do not overwrite or remove it.
- A separate stacked Portfolio DB worktree contains the four-file incremental Portfolio diff on top of an *unmerged* Cash SI DB PR. Do not modify, rebase, reset, or discard that worktree; use it as read-only reference for the Portfolio-specific hunks.
- The pending Cash SI **Java** PR edits shared constants and procedure declarations; the pending Cash SI **DB** PR adds its own column, parameter, and V006 migration/rollback. Both are independently owned.
- Existing Java code currently declares a Cash SI parameter for the previously planned *Cash-SI-first* DB baseline. If our PR ships first, that extra declaration must not remain in our standalone Java procedure call when the target DB package does not yet have the Cash SI parameter.

## Step 1 — protect and fetch

In each original checkout:
- Show `git status --short`, branch, `git diff --stat`, untracked files and `git worktree list`.
- Preserve every current modification. **Never** run `git reset --hard`, `git clean`, blanket `git restore`, stash+drop, or checkout/rebase over the dirty worktree.
- Run `git fetch origin main` for BOTH repositories with normal approved credentials. Confirm exact latest `origin/main` SHAs and whether either repository has incorporated Cash SI since the prior check.
- If fetch fails, do not claim a current baseline. Report it and stop dependent branch construction.

## Step 2 — choose the actual standalone base, then safely create fresh LOCAL worktrees

**If main already contains the prerequisite Cash SI code**, do not artificially remove it; report the changed reality and choose the correct current signature before editing.

**If main still lacks Cash SI**, our first-merge code must not depend on or bundle the pending Cash SI patch.

With main verified, create **two NEW clean, separate local branches/worktrees from the freshly fetched `origin/main`**:
- One for our standalone Java Customer/Flex + Portfolio change set.
- One for our standalone DB Portfolio change set.

Use unique descriptive names and paths. If names exist, inspect and choose alternatives rather than overwriting. Do **not** repoint existing Java `main`, the dirty DB branch, or existing DB worktrees.

Migrate **only our own six-file Java diff** from the old dirty Java worktree to the new Java worktree. Safely produce an exact local patch/diff as an intermediate artifact outside tracked folders and apply carefully with context checks; if upstream drift causes conflicts, resolve *only our own code* based on source evidence. Do not wholesale copy older source files over newer main or silently drop any changes. Verify original dirty worktree is unchanged.

For DB, extract **only the Portfolio-owned delta** from the stacked DB worktree against its actual Cash SI PR-head base. Recreate those Portfolio changes against fetched main **without importing Cash SI's column, procedure parameter, source condition, insert mapping, migration block, or rollback**. Avoid applying the entire stacked source file as a replacement.

## Step 3 — solve the positional Oracle procedure contract for OUR-first merge

**This is the most important technical gate.**

Read the actual base DB package spec/body and all Java procedure callers. In the previously reviewed contract, main had a trailing optional message-timestamp parameter, while the pending Cash SI PR added an additional Cash SI parameter and the stacked Portfolio patch added a Portfolio parameter after it.

**If we merge first and main does not contain Cash SI**, the standalone intended DB parameter order should be, subject to actual source:
- existing customer/account inputs;
- existing optional message timestamp;
- **our new optional Portfolio code immediately next**.

The standalone **new Java shared logger** must declare and bind exactly that target order, without `p_cash_si_id` occupying a nonexistent intermediate slot. Remove only our own unnecessary Cash SI compatibility parameter declaration and map entry from our standalone Java branch (and update targeted assertions). Do not remove or edit Harsha's pending Cash SI PR implementation, and do not change any unrelated existing Java stored-procedure caller.

**Crucial future-merge warning:** After our Portfolio version is deployed, subsequently inserting a Cash SI parameter **before** our Portfolio parameter would shift the positional binding and break our first-merged Java. The later Cash SI DB implementation must either:
- append its optional Cash SI parameter **after** the Portfolio parameter (with equivalent safe changes to the Cash SI Java callers, including the known timestamp omission), OR
- use a specifically approved compatibility plan with coordinated application/DB deployments and proof of safe binding.

Do not silently assume the pending Cash SI PR will merge without revision. Produce an explicit **before/after/proposed future** parameter-position matrix with exact names and Java call ordinal positions. Flag the required owner/reviewer agreement before anybody merges.

Also check old Customer Account procedure calls that omit optional parameters remain valid; check all relevant named/positional declarations, map keys and compiled call strings. Spring's map-name lookup does not eliminate positional JDBC binding.

## Step 4 — implement minimal standalone DB change

Only in the new clean DB worktree:
1. Add the Portfolio identifier header table column if absent; use the documented field width/nullability only where evidence supports them.
2. Add the Portfolio code as a **trailing optional** package spec/body argument on **the actual latest main**; do not insert a missing Cash SI slot in our first PR.
3. Extend the existing header insert column and values in corresponding order, preserving the original customer code derivation.
4. Add the required **Portfolio-only** release block in the existing versioned V006 deployment script consistent with project rules. Use the preceding column actually present on `main` (do NOT reference a nonexistent Cash SI column).
5. Add the required **Portfolio-only** rollback block; drop only our Portfolio column.
6. Preserve all other table/package/PLSQL behavior, including source-system condition logic and branch handling.
7. Check explicitly whether the main package's current source-system-specific customer-code handling supports the Flex path. If Flex logging would insert null/incorrect `CUSTOMER_CODE` due to use of a derived variable, **show the exact proof and smallest safe correction**. This is a correctness gate, not permission for unrelated rewrites.
8. Avoid copying Cash SI's four-file edits or deployment blocks. Do not alter a different Jira's unrelated DB branch.

If source/release conventions or Flex mapping show unresolved fundamental blockers, stop that risky edit and return a small evidence-based proposed correction rather than guessing.

## Step 5 — regression tests and final minimality checks

- Confirm no new eSales logging and no duplicate existing Customer Account log.
- Confirm the new Flex and Portfolio raw JSON forwarding still works and only the correct mapped branches log.
- Verify static type, source mapping, mapped alpha branch, customer/portfolio identifiers and the exact SQL parameter map.
- Update existing **focused tests** for the standalone DB signature (Portfolio code ordinal may change because the Cash SI slot is absent); use existing test infrastructure. Test the relevant callable binding indexes, not only parameter names.
- Run targeted tests from the previous successful 125-test suite with fresh XML reports. Confirm actual counts, failures/skips and execution, not merely `BUILD SUCCESSFUL`.
- Run `git diff --check`, inspect all changes against the freshly fetched main baseline and ensure no unrelated code, new logging of sensitive payloads, or hidden Cash SI hunks were introduced.
- Static SQL checks are useful but are **not** Oracle package compilation. No DEV DDL/DML or package deployment without my later approval.
- Report the pending business decisions: Portfolio identifier width, existing Mnemonic fallback semantics and whether logging failure should remain nonfatal.

## Deliverable — actual preparation, not another generic plan

In the SAME Copilot chat, give a concise normal report containing:
1. Latest fetched main SHA for each repo; whether pending Cash SI is absent/present.
2. NEW Java and DB local branch/worktree names, baseline SHAs and status.
3. Exactly which six Java files and four DB files changed, with a short minimality justification for each. Separate code changes owned by our two Jiras from all Cash SI code.
4. Precise **first-merge DB vs Java positional binding** matrix, and how the pending Cash SI owner must change their later DB/Java PR to merge safely.
5. Test commands, fresh test counts and results; exact static checks and remaining blockers.
6. Confirm the original dirty Java worktree, the unrelated dirty DB checkout and older Portfolio DB worktrees are all untouched.
7. State what requires Raghul/reviewer approval before commit/push and PR creation.

For independent review, produce a **new local, non-published evidence file** outside tracked source trees (plus separate full `.patch` companions if useful) containing the exact standalone Java and DB unified diffs relative to their respective fetched main base, procedure parameter matrices, release/rollback snippets and test results. Keep proprietary source local in the authorized development environment; do not copy it into a public/personal repository.

**Stop before staging, committing, pushing, opening PRs, deploying, rebasing pending author's branches or changing remote state.** Our goal is two clean, independently reviewable first-merge changes while preserving all existing work.
