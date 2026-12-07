# Copilot Agent — Implement Incoming Customer and Portfolio Static Logging

**Two new Scrumshine work items: Customer static logging and Portfolio static logging.** This is a detailed execution prompt for Copilot Agent running inside my *authorized* QFXLM Customer Service + DB repositories. The earlier Netting scheduler work is out of scope. Follow actual source and Jira/PR evidence before editing.

## Objective and context

Implement the two incoming-static logging tasks by reusing the team's existing **Cash SI incoming-static logging** implementation. I have access to:
- the **customer-service** Java repository and its branch creation workflow;
- the corresponding **database** repository;
- the **DEV Oracle database** for authorized read-only verification.

The two Jiras shown in the meeting are **C166472-44787 (Portfolio incoming JSON)** and **C166472-44789 (Customer static)**. Their intent:
- **Portfolio:** incoming ISG portfolio JSON must be logged to the established incoming-static header/details tables, including a *unique portfolio business identifier*.
- **Customer:** incoming customer static data must be logged correctly; Jira acceptance criteria refer to the relevant customer static type and both ISG/Flex-related source systems. Verify precisely how those two source systems are differentiated and how the customer identifier is represented.

**This is NOT the Netting GI or Netting Payment Release Scheduler.** Do not touch those Java classes, batch jobs or DB procedures.

## What the handover established

Harsha showed:
1. Incoming static-message header and details tables in the DEV DB and the external-branch configuration table.
2. Multiple external source systems for customer, cash standing instructions, Flex and portfolio. Portfolio configuration has different module/branch rows: **do not hardcode one branch or assume the FX row represents MM**.
3. Cash SI logging is already implemented in the **customer-service Java repository** and a matching **DB PR**; the Java review was still in progress during the meeting. Its reference is **Java PR #347**; the matching **DB PR is #4362**. Inspect their *latest* diffs and comments and current merge status.
4. The Java Cash SI change touches **CloudAmcCashSIDao**, **CloudAmcCustomerDao**, and **Constants**. It uses the existing Spring `StoredProcedure` contract, builds an Oracle incoming-message collection from numbered message fragments, passes source/type/branch and business-key inputs, calls `super.execute()`, and checks success/error outputs. **Read the real code** and preserve the existing behavior.
5. The DB Cash SI change adds a cash SI identifier in the incoming static logging procedure and matching table/DDL path. It adds a defaulted optional stored-procedure parameter to preserve older callers. Inspect the package *spec and body*, underlying table and collection type and any migration scripts.
6. Customer-account logging already has customer-related identifiers. Portfolio's correct unique key **was NOT confirmed in the meeting**; discover it from the actual incoming JSON/DTO and authoritative model rather than inventing `portfolio_id`.

## Start with repository safety

In both working copies:
- Print `git status --short`, branch, upstream, `git diff --stat`, and any untracked files.
- Identify and protect pre-existing edits. Never reset/clean/restore them wholesale.
- Read the two Jira descriptions and acceptance criteria if available, especially the customer source-system/static-type wording.
- Inspect both Cash SI PRs, review comments, changed files and actual base branches.
- Keep separate Jira scope and clear file-level traceability; if the two tasks share a DB migration, plan safe ordering and avoid duplicate changes.

Do not edit before discovering the correct Java entry points and DB contracts.

## Trace the current Java-to-Oracle flow

In the customer-service repo:
1. Locate the existing Cash SI DAO and incoming message logging helper/call site; review its new constants and exact values.
2. Find **Portfolio** inbound JSON receiver, service, model/DTO, and DAO that currently handles incoming portfolio details. Find the equivalent **Customer** path, including any existing customer-account and Flex logging.
3. Trace from endpoint/consumer to DTO, extraction of branch and business key, message splitting/chunking, construction of the Oracle `TAB_INCOMING_STATIC_MSG` collection, and final stored-procedure invocation.
4. Determine whether logging occurs before or after business persistence. Preserve sequencing and error behavior; do not duplicate logging for every nested item if the existing flow logs once per inbound message.
5. Reuse the existing StoredProcedure class / configuration, constants and error handling if compatible; avoid new frameworks, duplicated PL/SQL callers or a greenfield messaging flow.
6. Identify tests and fixtures for Cash SI, Portfolio and Customer; add only targeted coverage.

The Cash SI PR demonstrates parameters conceptually equivalent to:
`p_static_type`, `p_fo_branch_code`, `p_incoming_static_msg`, `p_in_or_out`, `p_msg_status`, `p_source_system`, customer code/account, and Cash SI business ID. Output includes success and error text. **Inspect exact current names, order, types and defaults**; these examples are not permission to copy Cash SI values into Portfolio or Customer.

## Investigate database contract and DEV state

In the authorized DB repo, inspect:
- incoming static-message **header and details** table DDL and migration conventions;
- the incoming-static logging package **spec and body**;
- Oracle incoming-message collection record/table type;
- existing code for customer code/customer account and Cash SI identifier;
- external branch source-system setup and any other source/type configuration;
- all package callers, especially older positional calls.

Using DEV access, run **read-only** SQL/Oracle metadata queries as appropriate to:
- verify columns and data types, nullability, indexes and keys;
- verify source systems, module, branch, IN direction and static type for the correct Portfolio MM configuration;
- identify existing customer and portfolio data/key patterns without exposing actual customer records;
- verify procedure arguments/defaults and currently deployed package version.

Do not print raw customer data, full JSON payloads, credentials, internal endpoints or actual account numbers. Do not infer correct code from UAT screenshots without confirming DEV or current code.

**Read-only access does NOT authorize executing production/staging writes, ALTER TABLE, package compilation or live MQ processing.** Prepare migration and testing scripts but do not execute DEV-changing commands unless I explicitly authorize them.

## Business key and mapping rules

**Portfolio**
- Find the real portfolio-unique identifier in payload/DTO, schema, validation or existing business DAO. Verify its data type/length and whether it is unique per portfolio or per branch/customer/module.
- Confirm whether header table already has a suitable column. If absent and Jira genuinely requires a new column, add the smallest schema migration, update the procedure's optional parameter and insertion mapping, and add Java parameter extraction at the correct DAO.
- Preserve raw incoming JSON text in the existing header/details message-chunk representation as Cash SI does.
- Derive source system, static type, branch and module from verified configuration/constants. Do not copy Cash SI identifiers.
- Validate null/missing portfolio ID behavior against existing conventions; do not fabricate a fallback from an unrelated reference number.

**Customer**
- Inspect whether customer logging already exists and what is missing for the two ISG/Flex sources.
- Verify whether the acceptance criteria require two distinct source-system values for the same customer static type, two different static types, or merely both source mappings available in the existing table. Do not unify them by assumption.
- Determine whether the business key should use existing customer code/account parameters or a new explicit column. Avoid adding duplicate customer fields without evidence.
- Confirm expected DTO/payload fields and branch identification from approved source.

## DB change requirements when verified

If database edits are needed:
1. Modify only appropriate migration/DDL, package spec, package body and associated tests/scripts.
2. Ensure Java input binding names/types agree precisely with Oracle declarations; preserve existing defaulted optional params and positional-call compatibility.
3. Insert/store the actual identifier in the header as required, preserving the details collection.
4. Follow the current Oracle naming, SQL uppercase/indentation, and existing change-history convention; add history entries only in project-required format.
5. Keep existing Cash SI/MLV/customer-account consumers unaffected.
6. Confirm relevant index or uniqueness expectations rather than silently creating a new uniqueness constraint.
7. Do not edit database rows manually to make a test appear to pass.

## Test matrix

At minimum cover:
- Correct Portfolio source system/static type and branch/module mapping.
- Correct Customer/Flex source mapping for the actual acceptance criteria.
- Identifier extraction from realistic *sanitized* JSON DTO fixtures.
- Existing Cash SI behavior unchanged.
- Oracle `TAB_INCOMING_STATIC_MSG` array/message fragment sequencing and contents.
- Correct procedure input keys, null/default handling, success-flag/error-message outputs.
- Empty payload, malformed JSON, missing business identifier, unknown branch/source, and duplicate/failed logging behavior as existing architecture dictates.
- Existing customer and MLV callers remain signature-compatible.
- No duplicate persistence when the same incoming event passes through shared service methods.

Run focused unit tests and relevant regression suites (use the repository's actual build tool/configuration), `git diff --check`, static compilation and SQL static checks if available. Give actual commands/test totals. If live DEV execution requires permissions, report that as *not run*, not as passed.

## Delivery sequence and decisions

1. **Investigate** current Java/DB source and reference PRs; list exact files, current behavior and verified business keys.
2. **Implement minimal verified changes** for Portfolio and Customer, keeping them distinguishable by Jira.
3. **Test and inspect diffs.**
4. **Report remaining blockers**—especially portfolio key naming/type and any unresolved Customer/Flex acceptance interpretation—without guessing or inventing fields.
5. Do **not** stage, commit, push, create PR, deploy, run live MQ, or mutate DEV DB unless specifically instructed later. Preserve all unrelated changes.

For anything uncertain, distinguish **verified in source**, **reported in KT/screenshots**, and **requires Harsha/Ragul confirmation**.

## Final report format

- **Existing reference:** exact Java PR, DB PR, classes, procedures, flow, and applicable review status.
- **Portfolio Jira:** real unique ID, matching Java and DB file changes, why each is needed.
- **Customer Jira:** exact source/type/customer-key mapping and edits; unresolved ambiguity if any.
- **Validation:** actual tests/build/SQL checks executed, pass/fail counts; what still needs DEV access/authorization.
- **Git:** precise modified/untracked files, unrelated changes preserved, no unapproved commit/push.
- **Questions:** only high-impact issues that source investigation could not resolve.

Proceed with investigation and implementation of verified requirements in the authorized local repositories. Avoid speculation, unapproved writes and unrelated refactoring.
