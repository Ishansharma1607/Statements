# Copilot Agent Prompt — Incoming Static Customer & Portfolio Logging

**Status:** Draft prompt; implementation not yet executed.

## Goal
Implement two assigned incoming-static logging Jiras in the existing Java customer-service repository and its matching database repository. One concerns Portfolio messages; the other concerns Customer messages received from external systems. Follow the existing, reviewed Cash Static logging implementation rather than inventing a new framework.

## Investigation
1. Inspect the actual Jira description/acceptance criteria and Git status in both repositories. Preserve all unrelated work.
2. Locate the Cash Static Java PR and matching DB PR; inspect all changed files, not just one code snippet. Check the PR review/merge state before using its behavior.
3. Trace how a received JSON payload reaches its DAO, how a shared Oracle message collection is built, how the incoming-static logging stored procedure is called, and how success/error outputs are handled.
4. In the DB repository, inspect the existing incoming-static header/detail table DDL, Oracle collection types, and logging package spec/body. Verify exact parameter names, order, optional defaults, column names, business keys, and index/constraint impact.
5. In authorized DEV database access, use **read-only** metadata/SELECT queries to verify configured external source, static type, branch/module and direction. Do not execute schema changes, INSERT/UPDATE/DELETE, or live message logging without explicit permission.
6. Identify the real unique portfolio key in source JSON/DTO/table documentation, and verify how both customer-related sources should be logged. Do not guess column names or turn differing source systems into the same type without evidence.

## Implementation, only after verifying contracts
- Make the minimal Java change at the correct incoming-data DAO/service boundary, reusing project constants, message chunking/Oracle array handling, and the existing logging helper where possible.
- Make matching minimal Oracle DDL and package spec/body changes only where required. Preserve existing callers through verified optional parameters/defaults.
- Reuse common status/error reporting, source-system mapping and branch resolution.
- Keep Portfolio and Customer changes traceable to their respective Jira IDs/branches; do not mix unrelated tasks.

## Tests & report
Add focused tests for parameter maps, JSON identifier extraction, Oracle array construction, success/failure outputs, empty/null keys, correct static type/source system, no unintended existing-flow changes. Run targeted and relevant regression tests, `git diff --check`, and build when possible; report exact commands and counts. Confirm DB package compilation only if actually executed with authorization.

**No commits, pushes, PRs, deployments, destructive Git operations, live MQ calls, or DEV DB writes without explicit approval.** No secrets, customer data, or proprietary source in logs or reports.

Return:
1. Evidence-based existing flow and verified file/procedure mappings.
2. Exact changes made, by repository and Jira.
3. Tests actually run and results.
4. Remaining source-field, DBA, or business-rule blockers.

If an essential business key or data contract is unknown, avoid inventing it; implement only the independently verified portion and flag the precise blocker.
