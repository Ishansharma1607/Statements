# Copilot Agent — Phase G: Finish Portfolio DB Work on the Pending Cash SI PR

**Continue in our EXISTING Copilot Agent session after Phases B–F. Do not restart the investigation. The first original Copilot session was deleted, but the current session is continuous.**

## Decision — proceed now, locally

We know the existing Cash SI database pull request is **still OPEN** and includes four files: the incoming-static header DDL, stored-procedure package, release `V006` migration and rollback `V006` migration. The release + rollback scripts are required by the project's existing deployment convention, **not arbitrary extra changes**.

**Choose option 1: stack our Portfolio-only DB patch on the latest *actual head* of that pending Cash SI PR.** This is more compatible than independently adding procedure parameters/columns on a main branch that lacks the Cash SI changes. Do not wait for the owner to return just to prepare our local patch. Do not assert the PR has merged or that its code is approved.

The user explicitly authorizes: fetching current remote refs, creating a **new local isolated branch/worktree** from the current reference PR head, and making the smallest necessary **local source-code changes**. The user does **not** authorize commits, staging, pushes, PR creation, deployments, live MQ sends, Oracle schema modifications or DEV data changes.

## Preserve everything already done

1. First inspect the local status of all existing checkouts and `git worktree list`. Preserve:
   - The unrelated dirty DB feature checkout and its four modified files and old untracked compile log.
   - The earlier clean Portfolio DB branch/worktree created from the then-latest `origin/main`. Do not reset/repoint/overwrite it.
   - The six uncommitted Java files (four source, two test), plus its previously successful **125 focused tests**.
2. Do not run `git clean`, `reset --hard`, a blanket `restore`, stash or rebase against an existing dirty checkout. Do not accidentally commit someone else's DB changes.
3. Keep the Java implementation unchanged unless you discover a *specific and demonstrated* DB signature mismatch; report it before modifying Java.

## Step 1 — obtain the CURRENT remote PR head

From the DB Git repository:
```sh
git fetch origin main
git worktree list
git status --short
```

Fetch the **pending Cash SI DB pull request's current head**, using the approved company Git remote and either its exact source branch or the provider's PR-head ref (e.g. `git fetch origin pull/<PR_NUMBER>/head` where supported). The PR identifier and branch were already established in this conversation; inspect the actual PR metadata or local refs to avoid guessing.

Compare and record:
- latest `origin/main` SHA;
- fetched Cash SI PR head SHA;
- whether `origin/main` now contains all of Cash SI (if the PR merged meanwhile);
- Cash SI-specific DDL, procedure spec/body, `V006` release and rollback changes at the chosen baseline.

**Choose base:** if the latest main now incorporates the approved Cash SI changes, base on `origin/main`; otherwise base on the current Cash SI PR head. Do NOT use a stale local PR simulation/merge ref as if it were its latest head.

If auth prevents fetching the reference head, stop any implementation dependent on it; report the exact failing command. Do not silently fall back to the stale main or fabricate Cash SI changes.

## Step 2 — create a NEW local Portfolio branch/worktree

Use a fresh unique Portfolio-stacked branch name/path, for example:
`feature/portfolio-incoming-static-on-cash-si`
and a sibling worktree `../qfxlm-db-portfolio-on-cash-si`.

The baseline MUST be the fetched actual PR head (or main if main already includes Cash SI). Verify this with `git rev-parse HEAD`, base SHA, `git status --short`, and `git worktree list`.

The prior Portfolio-from-main worktree and unrelated DB checkout must remain unchanged. If a suggested branch/path already exists, choose a unique one rather than overwrite/delete it.

**No staging or commit.**

## Step 3 — IMPLEMENT the minimum Portfolio-only DB patch

Inspect Cash SI's existing code and conventions, then make the smallest Portfolio delta **only in the new stacked worktree**:

1. **Header table DDL:** add the new Portfolio business-code column with the verified schema width and nullability. Keep Cash SI column and every old field untouched.
2. **Package spec + body:** add one new trailing, defaulted Portfolio-code input parameter after the already-present Cash SI parameter; preserve all existing names, defaults, parameter order and callers.
3. **Header INSERT mapping:** insert the Portfolio code correctly with the corresponding new input parameter. Do not modify the Cash SI branch/condition or customer-account logging behavior.
4. **Release `V006` migration:** add a distinct Portfolio-owned block using the *same established deployment helper and script style* as Cash SI, without re-adding Cash SI's column. Insert in the correct file/order according to conventions.
5. **Rollback `V006` migration:** add a distinct Portfolio-only drop block, and NEVER change/delete the Cash SI rollback owned by the prerequisite PR. Critically, the **incremental diff against the Cash SI PR head** must only add the Portfolio rollback block; it must not newly delete or roll back Cash SI. Existing Cash SI rollback remains part of its own parent PR.
6. Review procedure parameter binding order and types against our unchanged Java DAO, including any Cash SI compatibility placeholder in Java. Confirm named and positional existing callers are not broken.
7. Validate the identifier field from the existing Portfolio DTO/schema. Existing converter may fall back from PortfolioCode to Mnemonic; **do not assert mnemonic is globally unique** or modify conversion logic without proof.
8. No unrelated SQL cleanup, business-flow rewrite, mass reformatting, extra DB flags or unnecessary auxiliary files. Limit to header DDL, package, deployment release and rollback; two scripts have the same base filename but different folders.

**Important migration logic:** If the project requires a new migration version or unique release identifier rather than extending `V006`, follow verified repo conventions and explain exact reason. Do not invent versioning rules.

## Step 4 — verify and finalize local patch

Run read-only static validation and `git diff --check`. Use `git diff <BASE_SHA>` from the stacked PR baseline to prove the incremental delta is Portfolio-only.

Check:
- header DDL, package spec and body use same Portfolio column/type;
- procedure declaration, Java bindings and insert align;
- no duplicate Cash SI deployment block in our incremental delta;
- Portfolio rollback affects only its own column;
- no legacy path or old code changes;
- no new raw JSON/parameter-map sensitive logging.

Do not run DDL/DML or deploy anything in DEV. If available, DEV **read-only** metadata queries are fine, but do not claim a successful compile unless actually executed with explicit authorization.

For Java, retain the existing six-file local patch and 125 passed focused tests; do not rerun a large cleanup or add a new Java feature.

## Deliverable — implement, do not stop at another planning prompt

Give a compact report:
1. The **fresh main SHA, Cash SI PR head SHA**, and which base was used.
2. New local branch/worktree location and clean initial status.
3. Exact files changed and line-by-line ownership: **Portfolio-owned additions only** against the selected Cash SI baseline.
4. Package/DDL/release/rollback consistency and precise `git diff --check` result.
5. What remains unverified (live Oracle compile; mnemonic uniqueness; any business-owner decision).
6. The status of all three DB checkouts plus Java; confirm no original edits were lost and **no stage/commit/push/PR/deploy** occurred.
7. Note that a future PR must be stacked against Cash SI or rebased onto main **after** Cash SI merges, so it does not inadvertently present Cash SI as our own changes.

Proceed with the local implementation NOW once the latest PR baseline is fetched successfully. Do not request repeated permission for the authorized local branch or local DB edits. Stop only on a real access or contract blocker.
