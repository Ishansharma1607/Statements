# Copilot Agent — Phase J: Prepare Our Customer/Portfolio PRs to Merge Before Cash SI

**Continue in the SAME current Copilot session after Phases B–I. Do not restart the implementation.**

## New decision and objective

Harsha said **our PR can merge first**, and she can pull our changes into her pending Cash SI PR later. She is checking the separate Cash SI Java parameter-order issue. This changes the merge sequence: **our Portfolio DB worktree currently builds on Harsha's unmerged Cash SI PR head**, so it cannot be sent as-is for a PR targeting main.

Prepare **two independent, minimal local feature branches** based on each repository's **freshly fetched latest origin/main**: one for our Customer/Flex + Portfolio Java changes, one for our Portfolio DB changes. Adapt the Java and Oracle procedure contracts to work **without Cash SI code if that code isn't yet in main**.

**Authorized:** fetch, create new isolated local branches/worktrees, port *our own* implementation to them, make narrowly needed changes for the independent package signature, and run local tests/static checks.
**Not authorized:** stage, commit, push, create PRs, merge/rebase Harsha's PR, deploy, or run DEV Oracle DDL/DML/package compilation. Don't alter unrelated existing checkouts.

## 1. Protect existing work

First record `git status --short`, `git diff --stat`, current branch/HEAD/upstream, and `git worktree list` for:
- Original Java `main` checkout: six unstaged modified files (four production, two tests), with **125 focused tests previously passed**.
- Original unrelated dirty DB checkout on another Jira branch: four modified DB files and an old untracked compile log.
- Prior clean main-based Portfolio DB worktree.
- Existing **Cash-SI-stacked Portfolio DB worktree** with four unstaged Portfolio-only DB files.

**Do not switch branches in dirty checkouts. Never use blanket reset/restore/clean, stash, force overwrite, or copy whole outdated source files over newer files. Preserve every original.**

## 2. Fetch latest main, create two new LOCAL worktrees

For each repository:
```sh
git fetch origin main
git rev-parse origin/main
git worktree list
```
Create unique local branches/worktrees from freshly fetched `origin/main` after checking names/path collisions. Suggested branches:
- `feature/incoming-static-customer-portfolio-java-first`
- `feature/incoming-static-portfolio-db-first`

Use `git worktree add -b <unique-branch> <new-sibling-directory> origin/main`. Verify each new `HEAD` equals the newly fetched main SHA, and each worktree started clean. **Do not git pull into the old dirty checkouts.** If fetch/authentication fails, stop rather than using a stale baseline.

## 3. Java: carry over our verified feature changes, no unmerged Cash SI dependency

Transfer the original six-file Java diff carefully into the new Java worktree, resolving only genuine conflicts with newer main. Keep:
- Exact raw incoming JSON forwarded for Flex customer and Portfolio only.
- Existing branch/source resolution, static types, customer base number and Portfolio business code.
- One shared incoming-static logger, established Oracle message array/UTF-8 segmentation, and compatibility overloads.
- Security redaction (no full payload fragments or stored-procedure input/output map logging).
- Existing customer-account logging untouched; no duplicate logging and no new eSales logging.
- Existing tests and the smallest necessary updated assertions.

**Critical positional change:** Our prior Java logger registers optional `p_msgtimestamp → p_cash_si_id → p_portfolio_code` because the DB branch was stacked on Harsha's Cash SI PR. If the freshly fetched Java/DB main does not yet contain Cash SI, our standalone Java must **omit `p_cash_si_id` declaration and map entry**, and declare `p_msgtimestamp → p_portfolio_code` in the same order as our standalone DB package. Remove any now-unused `P_CASH_SI_ID` constant **only from our new local feature patch**, not from the original checkout or Harsha's PR. If main has Cash SI now, follow its actual approved signature instead. Do not recreate the other developer's Cash SI Java code.

## 4. DB: Portfolio-only patch against main (not Harsha's branch)

Read the latest main package spec/body, `QLM_INCOMING_STATIC_MSG` DDL, header INSERT, deployment/rollback conventions and source conditions.

If main lacks Cash SI:
1. Add only `PORTFOLIO_CODE` (verify datatype/length) to the incoming static-message header DDL, positioned after a column **actually present in main**.
2. Add only trailing optional `p_portfolio_code ... DEFAULT NULL` **after `p_msgtimestamp`** in package spec and body.
3. Extend header INSERT columns/values with `portfolio_code` / `p_portfolio_code`.
4. Add Portfolio-only release logic to the correct V006 migration script, using an existing preceding column, not a nonexistent Cash SI column.
5. Add Portfolio-only rollback dropping **only** `PORTFOLIO_CODE`.
6. Add **no** Cash SI field, parameter, source condition, INSERT mapping, deployment block or rollback block. All old procedures and legacy source behavior must remain unchanged.

If Cash SI has already been merged into fetched main, keep its existing approved changes and append only the Portfolio delta.

**Customer/Flex verification (important):** The current DB procedure inserts a local derived `lv_customer_code`; inspect the **full procedure body** to confirm this variable is populated when source is `FLEX_ISG`. If it is only set for `ISG_CUST_ACC` or other sources, the new Flex message may silently insert a null customer identifier. Make the **smallest required source-specific correction** only after proving the issue from source; preserve legacy behavior and include a focused check.

Keep migrations consistent with actual project conventions. Four DB files are legitimate; avoid broad formatting/refactors or new infrastructure.

## 5. Cross-repo validation and future Cash SI integration

- Compare exact Java `StoredProcedure` declarations and IN/OUT parameter positions to the new DB package spec and body. Spring JDBC positional binding means the map's named keys alone won't prevent shifts.
- Check older callers that omit defaulted trailing parameters remain compatible.
- Verify correct Portfolio and Flex identifiers are stored, correct branch/source mapping, logging counts, fragment array, errors, security logs.
- Rerun targeted Gradle tests with fresh XML reports; report tests actually run, failures/skips. Run `git diff --check` in both new worktrees. Do not bypass corporate build restrictions.
- No claims of live Oracle compilation/DEV persistence unless authorized and actually performed.
- Keep Portfolio mnemonic fallback uniqueness and code width confirmation marked as open business decisions.
- **Future merge:** after ours lands, Harsha should update/rebase both Cash SI PRs onto new main, add Cash SI's parameter **after our trailing Portfolio parameter** (assuming no new package contract revision), and adjust Cash SI Java positional declarations and shared constants/DAO overlap. Do not edit Harsha's PR now.

## 6. Report before any publishing

Return concise evidence:
1. Fetched main SHA for Java and DB; new local branch names/worktree paths and Git status.
2. Exact independent six-file Java diff and Portfolio-only DB diff relative to their respective new main bases; any new main conflicts resolved.
3. Exact standalone Java/DB positional parameter contract.
4. Whether Flex customer code is actually stored by PL/SQL; any minimal correction.
5. Tests/validation performed and remaining live Oracle/business sign-offs.
6. Confirmation original Java checkout, unrelated dirty DB checkout, historical clean worktree and previous Cash-SI-stacked Portfolio worktree are **untouched**.
7. What Harsha must do after ours merges.

**Proceed with authorized local code preparation and testing. Do not stage/commit/push/create PR or deploy until I explicitly approve the final independent diffs.**
