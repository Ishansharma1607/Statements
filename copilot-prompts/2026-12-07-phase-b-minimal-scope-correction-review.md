# Copilot Agent — Phase B: Minimal Scope-Correction Review (Customer + Portfolio)

**Important:** The earlier Copilot chat was deleted. Treat prior agent explanations as unverified; the existing working-tree changes may still be present. This is a **surgical review / correction** task, not permission to rewrite working code.

## Non-negotiable first step

Inspect both actual local repository checkouts and the current diffs, including branch, upstream, untracked files, and changes that predated these two Jiras. Do not discard existing work. Current reports indicate the Java checkout is on main and the DB checkout is on a feature branch for a different Jira; do not mingle unrelated changes or make new commits.

### Evidence already available from the user's Jira screenshot
The **Customer** Jira's acceptance criteria call for **two separate source-system routes**: the Flex source and the ISG **customer-account** source, under the customer static type. This is NOT evidence that an unrelated eSales source is equivalent to the customer-account source.

The prior Copilot implementation reportedly added Flex and eSales logging, but **missed the pre-existing customer-account route**. Reconcile this discrepancy against actual Jira, constants, source-to-branch configuration and Java call paths. Treat the screenshot as the intended sources unless newer authoritative Jira/reviewer directions supersede it.

## Mandatory review and scope checks (NO EDITS IN THIS PASS)

1. Find the existing **customer-account** ingestion/DAO route and prove whether it already logs incoming static messages. If it does, do not add duplicate logging. If it does not, show the smallest addition reusing the common logger.
2. Identify every **new eSales-specific line** introduced by the prior agent. Explain which Jira criterion authorizes it. If none, propose removing ONLY those new unapproved lines; do not remove pre-existing eSales business behavior.
3. Verify the Flex path is in scope and whether it logs once per inbound payload using the correct static type and source value; retain only necessary raw-JSON forwarding.
4. For Portfolio, trace the actual portfolio key from incoming DTO and converter to business persistence; distinguish the primary portfolio code from the historical fallback mnemonic. Do not label the mnemonic guaranteed unique without domain evidence. Propose the minimal behavior matching the existing business data contract, and clearly flag unresolved uniqueness requirement.
5. Inspect reference Cash SI Java/DB changes and current merge state through the approved company environment where available. Determine whether those changes are in the target baseline or only in a separate PR. Do not treat Cash SI's column, parameter, constants or rollback as owned by Portfolio simply because the old agent copied them into a combined diff.
6. Audit **both separate migration scripts** (release vs rollback), table DDL and procedure spec/body: Portfolio-owned migration must not drop Cash SI's independently owned column. Avoid duplicate/add-again migration when the Cash SI PR is present, even if merged after this branch was created.
7. Check that optional stored-procedure arguments preserve actual named and positional call-site compatibility and that the existing package body/insert mapping matches the spec.
8. Check old methods and tests: no removed/overwritten existing logic, unchanged older consumers, no weakened assertions, no duplicate logging per branch or payload, and no unnecessary changes outside this requirement.
9. Judge minimality by *required changed lines*, not a target number of files. Java + tests + package + table + release/rollback scripts can all be legitimate.

## Provide exact proposed corrections for approval

Before any edits, return a concise table with:
- file and method;
- current diff excerpt;
- KEEP, REMOVE *new-only* candidate, CHANGE to requested customer-account route, or BLOCKED;
- reason grounded in the exact Jira/PR/current source;
- smallest proposed patch.

Then show:
- precise requested customer-account vs presently added eSales coverage;
- unique portfolio identifier evidence and missing decision, if any;
- Cash SI ownership and safe migrations, especially rollback;
- tests needed for both source paths, actual JSON, Oracle parameter map, status handling, and logging count.

**Stop after presenting the proposed minimal patch. Do not edit anything until the developer approves.** No git clean/reset/restore, broad reformat, source deletion, staging, committing, PRs, DB writes, or deployments. If network/auth prevents tests, report the exact error, not test success. Use only authorized systems; do not publish corporate code or actual customer data.
