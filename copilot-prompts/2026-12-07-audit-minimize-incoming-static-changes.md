# Copilot Agent — Audit and Minimize Existing Customer + Portfolio Changes

**Task type: CODE REVIEW / MINIMAL CORRECTION, NOT REIMPLEMENTATION**

My previous Copilot Agent conversation was deleted. The **existing local working-tree edits may still be present**, but you have no memory of how they were produced. Inspect the actual repositories and code; **do not trust prior agent claims without verifying them**.

I am working on **two separate incoming static-message logging Jiras (Customer and Portfolio)** within my authorized QFXLM customer-service and DB working copies. Before any more implementation, verify that the current uncommitted changes are truly required, correct, minimal, and safe. Keep old functionality unchanged.

## 0. First action — protect the existing working tree

In BOTH repositories, start by showing:
```sh
git status --short
git branch --show-current
git diff --stat
git diff --check
git diff
git diff --cached
git ls-files --others --exclude-standard
```
Also review commits between current HEAD and the appropriate remote base, and determine which files were modified **before** this task if possible. Do not mistake an untracked file for a file you should delete.

**Do not run** blanket reset/restore/clean, checkout over modifications, format-all, rebase, merge, or amend. Do not use `git reset --hard`. Do not commit, push, stage, create PRs, deploy or mutate DEV DB. Do not discard any source even if it looks wrong; investigate and report first.

My previous agent reported modifying five Java files (message processor, shared customer DAO, constants, two related test classes) and four DB files (package spec/body, table definition, release ALTER script and rollback ALTER script). **Verify the actual paths and separate release/rollback scripts—two may share the same filename.** Count alone does not prove scope creep; justification must come from exact diffs.

The previous agent said focused Gradle tests and live Oracle compilation **did not run**, due to dependency/network and DEV tooling restrictions. VS Code diagnostics and `git diff --check` alone do **not** mean the implementation is correct.

## 1. Read the authoritative requirements and baseline FIRST

- Read the current **Portfolio** Jira's description/acceptance criteria and the current **Customer** Jira's description/acceptance criteria, including exact source-system labels, static types, required columns, and business keys. Do not silently reinterpret wording.
- Inspect the complete existing Cash SI incoming-static Java and DB reference PRs, including their actual latest merge/review state (if accessible through company SSO).
- Compare the current working-tree files against **their own correct baseline**, not an unrelated branch. The local Java `main` previously lacked the Cash SI reference PR, so check whether any Cash SI implementation has been redundantly copied into our changes or later merged upstream.
- Inspect existing ingestion, shared DAO, Oracle package spec/body, header DDL, release/rollback migrations and test conventions.
- Treat older Copilot summaries as hypotheses, not evidence.

## 2. Major suspected Customer scope mismatch — verify before accepting

The previous agent reported handling one Flex/PMM customer source and an eSales customer source, but the **Customer Jira screenshot explicitly mentioned a different ISG customer-account source alongside Flex**.

Check the **exact Jira strings against Java constants, inbound consumer routes, `QLM_EXT_BRANCH`, DTOs, database static-type rules and existing customers**. Determine whether:
- The eSales source truly satisfies the requested customer-account path;
- It is a separate third source that was added out of scope; or
- One required customer-account flow was omitted.

Do **not** assume these source systems are synonyms or globally replace identifiers. If you identify a concrete mismatch, make a **minimal scoped recommendation** (or small correction after documenting proof), and enumerate every affected test. Avoid inventing a new event consumer.

## 3. Portfolio business key correctness

The earlier agent claimed:
- Primary inbound portfolio identifier comes from a PortfolioCode-like source field;
- A converter historically falls back to a Mnemonic-like field;
- The authoritative portfolio model uses a code with a fixed maximum length and a composite branch key;
- The header logging table and procedure acquired a portfolio identifier.

Verify in actual JSON/DTO, converter, domain/schema, and persistence code:
- Whether the fallback is valid as the **unique logging key**, not merely as a display or processing fallback.
- Whether the new column type, size, null rules and named/positional Oracle parameter behavior match the reference domain.
- Whether the logging code should run once per **message**, once per branch, or on another existing boundary; ensure no duplicate log due to nested/repeated DAO invocation.
- Whether the original JSON forwarding required modifying a shared message processor or can use data already available.
- Whether module/branch/source come from real mappings rather than a hardcoded value.

Do not add or rename columns/parameters based on intuition.

## 4. File-by-file minimality review

For **every modified line** in BOTH repos classify it:

- **KEEP — required:** cite the exact Jira criterion and why this line is necessary.
- **KEEP — compatibility:** necessary for existing callers / backwards compatibility / reference PR parity.
- **REMOVE candidate — proven unrelated or redundant:** show exact diff and why existing code already covers it.
- **QUESTIONABLE — need evidence:** identify the source or team decision required.

Specifically audit:
- Shared Java message processor: were all added method overloads, extra raw JSON arguments, try/catch and branches required?
- Shared customer DAO: should customer and portfolio logging use existing paths rather than copying large blocks? Do not refactor old paths for elegance.
- Constants: duplicate values, naming, routing code and unused constants.
- Test changes: did old assertions/test cases get deleted, weakened, or made to pass by mocking away real behavior?
- DB package spec/body: exactly one new required parameter/insert field, correct defaults/order and no changes to unrelated procedures or existing Cash SI/customer paths.
- Table DDL and release/rollback scripts: only the Jira column(s); avoid introducing the Cash SI column a second time if the reference PR already owns it. Rollback must undo only changes owned by this feature and not remove a previously existing column.
- Any extra files/dependencies/config changes: explain or propose elimination.

**Do not reduce the number of files at the expense of correctness.** Multiple files are legitimate when necessary for Java+DB+tests+migrations; the goal is minimal **semantic diff**, not an artificial file count.

## 5. Preserve old functionality and prove contracts

Trace the complete existing inbound flow for both message types and compare before/after:
- JSON consumer → DTO → DAO → message fragment collection → Oracle procedure → header/details tables.
- Existing customer-account, Cash SI and other static flows must remain unchanged.
- Verify source-system versus static-type separation and the external alpha-branch mapping.
- Review 4,000-byte fragmentation and sequence semantics with current implementation; avoid breaking UTF-8 or Oracle size limits.
- Verify Oracle defaulted params remain compatible with existing named and positional callers. Check the behavior when optional arguments are omitted.
- Check success/error outputs, exception propagation and whether failure to log should fail business processing under established conventions.
- Verify no sensitive JSON/identifiers were added to logs.

## 6. Evidence and test discipline

Run only tests/validation available **without unauthorized DB writes or external deployment**.
- Focused unit tests and relevant regression tests if Gradle dependencies are accessible.
- `git diff --check`, Java compile or IDE diagnostics, and static SQL signature checks.
- Read-only DEV metadata inspections, if safely available and explicitly permitted.
- Compare the new tests' expectation against real business requirements.
- If Gradle authorization or Citi plugin resolution still blocks execution, report the exact commands/errors; **do not change Gradle build config or dependencies to work around corporate access controls**.
- Do not claim Oracle package compilation, successful live persistence, or PR-ready status without actually verifying it.

## 7. Output and edit restrictions

**PHASE A — AUDIT FIRST (NO EDITS):**
Produce a concise table by repository/file: current edit, Jira requirement served, evidence, KEEP / REMOVE-CANDIDATE / QUESTIONABLE, and smallest safe recommendation. Highlight:
1. Customer requested source-system mapping versus what current code implements.
2. Portfolio code vs fallback semantics.
3. Shared DAO/message processor modifications that may be unnecessary.
4. DDL/release/rollback migration overlap with the unmerged/merged Cash SI reference.
5. Gaps in tests and DEV verification.

**Do not make changes yet during Phase A.** This is a protection against losing work after the previous Copilot session was deleted. Stop and show me the exact proposed reduction diff, grouped by Jira, before applying any removal or refactor.

For any subsequent edits after my approval: implement only the proven fixes; never wipe old code, never overwrite unrelated work, never reimplement from scratch, and keep Java and DB Jiras reviewable independently. Do not stage/commit/push/deploy unless I separately authorize it.

**Final reply to me:** brief actual findings, suspicious changes, recommended smallest diff, precise commands/tests, and what still needs confirmation. No generic reassuring claims.
