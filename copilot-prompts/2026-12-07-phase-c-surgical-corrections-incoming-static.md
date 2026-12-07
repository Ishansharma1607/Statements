# Copilot Agent — Phase C: Surgical Corrections Only

**Use this in a NEW Copilot session in the two authorized local repositories.** The previous session was deleted, but its working-tree changes are expected to remain. Never treat its verbal summary as proof. This prompt follows the completed Phase B audit and should **not** restart the implementation.

## Objective

Make the **smallest evidence-supported corrections** for two independent Jiras:
- Incoming **Customer** static logging: the newly required Flex customer path; the **customer-account path already exists and logs**, so do not duplicate it.
- Incoming **Portfolio** static logging: preserve the inbound JSON and portfolio code in the existing incoming-static logging procedure.

A separate **Cash SI** reference implementation owns its own identifier and migration. New eSales logging was added in the earlier agent attempt but is **not justified** by the provided Jira evidence.

Avoid touching any old unrelated processing, unrelated migration ownership or existing successful customer-account, Cash SI, or eSales behavior.

## Step 1 — safeguard and show true status

In each repository run read-only Git commands:
```sh
git status --short
git branch -vv
git diff --stat
git diff --check
git diff
git diff --cached
git ls-files --others --exclude-standard
```
Check whether the Java checkout is on `main`, and whether the DB checkout is on a **different Jira's existing feature branch**. Identify pre-existing changes. **Do not switch, rebase, stash, cherry-pick, reset, restore, or clean while modifications are present.** Do not overwrite the unrelated older compile log. If work cannot be safely isolated without additional Git operations, **stop and give me a concrete safe plan**; do not make the move yourself.

## Step 2 — corrections supported by Phase B

**Customer:**
1. Confirm the Jira screenshot/source requirement and trace the *existing* customer-account static logger, its current static type and Oracle parameters. Do not add a second logger. Do not silently change existing customer-account static type to satisfy ambiguous wording.
2. Keep the minimal newly added Flex/PMM raw-JSON propagation and logging, with source/type derived from the established configuration, preserving all existing business processing.
3. **Remove only newly introduced eSales-specific JSON forwarding, logging overloads and corresponding newly changed test expectations** because the Jira did not request this third source. Preserve all pre-existing eSales methods, signatures, flows, branch lookup, response behavior and tests unchanged.
4. Check that any removed overload is not now used by the approved Flex or Portfolio flow.

**Portfolio:**
1. Keep the minimal raw-JSON propagation, existing DAO branch loop, and one logging call at its established per-branch boundary. Do not add another receiver or new framework.
2. Keep the new portfolio header field and optional procedure input **only if schema and domain mapping are verified**.
3. The prior business converter uses the primary portfolio-code field with an existing mnemonic fallback. **Do not change converter or claim the fallback is uniquely identifying** without verified domain approval. Report this limitation rather than inventing another key.
4. Verify the actual payload and its byte-aware fragmentation into sequential Oracle message pieces. Preserve current behavior for old messages and handling of failures.

**Common code:**
1. Look for unnecessary refactoring, duplicate constants, wide formatting diffs, changed old branches or weakened tests. Remove only genuinely redundant **new** code supported by evidence. Keep compatibility overloads where existing callers rely on them.
2. Audit any newly added logging of an entire Oracle input-parameter map or raw JSON. Do not introduce exposure of customer/account/portfolio identifiers or private payloads into logs; use minimal redacted diagnostic context consistent with existing policy.
3. Do not reduce the number of touched files just for appearance—Java, tests, DB package, table DDL and two migration scripts may all be legitimately needed.

## Step 3 — DB migration ownership is a HARD GATE

The audit established:
- The Cash SI reference owns a cash identifier, parameter and migration.
- The current local base **does not contain that reference as an ancestor**.
- The older agent put Cash SI and Portfolio columns into one combined release/rollback delta.
- Current rollback would drop the separately owned Cash SI column.

**Do not solve this by blindly deleting Cash SI references from the package**: that could break the combined package's current compile contract. Do not copy the reference PR into this feature merely to make it compile.

Before any DB edit:
1. Compare actual current branch/base, Cash SI reference code and migration scripts; inspect package spec **and body** and the Java binding order.
2. Show two dependency-safe choices: (A) create Portfolio-only migration on top of approved Cash SI baseline, or (B) coordinate a deliberately joint release with DB owner. State whether each choice can be executed with the current branch state.
3. Propose exact release/rollback ownership: the Portfolio feature's rollback must **never drop a Cash SI-owned column**.
4. Check the actual migration file version and both release and rollback directories. Do not bump or rewrite other migrations without project rules.
5. If the correct baseline/merge order is unresolved, **leave the DB diff untouched and mark it BLOCKED**, with the exact decision needed. Avoid unauthorized DB writes or package compilation.

## Step 4 — tests and proof

Correct tests without deleting/weaking original behavior:
- Capture **exact raw JSON** passed to the newly approved DAO paths.
- Verify correct source/type/business key and logging-call counts for Flex and Portfolio.
- Verify existing customer-account logging is preserved and **not duplicated**; its established type stays unchanged until reviewer confirmation.
- Verify pre-existing eSales path and old method signatures remain unchanged.
- Test actual Oracle parameter declaration/order against package contract, result/error outputs, null/defaults and message fragmentation, as test infrastructure permits.
- Make explicit test for portfolio primary code; test fallback parity, but do not assert mnemonic uniqueness without domain evidence.

Run `git diff --check`, targeted compilation/tests if corporate dependencies are available, and report errors literally. Do not bypass company Artifactory permissions or modify the build just to get tests running. Existing Gradle wrapper authorization failure is NOT a test pass; an old DEV compile log is NOT evidence current SQL compiles.

## Required execution stages

**Stage 1: Safety + DB dependency decision (read-only).** Briefly show source-based finding: Can we safely apply Java new-only eSales removal with no other behavior impact? Is current DB feature baseline safe to edit? Which tests are relevant?

**Stage 2: Perform only Java corrections that are fully proven safe** (new-only eSales forwarding/logger/test changes, and directly necessary targeted tests); preserve existing approved Flex + Portfolio code. You may execute these in local working copy after confirming original methods remain unchanged. Do not touch any DB files if the dependency gate remains unresolved.

**Stage 3: Report precise before/after diff, tests and blockers.** List each removed/new line category and why. Include exact local status in BOTH repositories. Do not stage, commit, push, create PRs, switch branches or mutate any DEV database.

**Stop immediately for approval** before any risky removal of pre-existing code, destructive Git operation, or DB schema/package/migration change under ambiguous Cash SI ownership. User approval must come from the developer, not an assumption from this prompt.

The deliverable is a smaller verified working-tree patch with **zero unnecessary new eSales behavior**, no duplicate customer-account logging, and a clearly documented DB migration dependency.
