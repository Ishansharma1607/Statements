# Copilot Agent — Incoming Static Logging: Portfolio and Customer

**Status:** Draft prompt. The exact internal project, Jira numbers, source-system codes, package names and PR links are available inside the authorized corporate repositories and Jira. This copy is deliberately sanitized because this GitHub repository is public.

You are working on two related Java + Oracle tasks: persist incoming **Portfolio** and **Customer** static messages. The developer has access to the **customer-service** and **database** repositories and a **DEV Oracle database**.

## Authoritative references

- Read both actual Jira tickets and acceptance criteria in the corporate system.
- Locate the existing **Cash SI incoming static-message logging** Java PR and the corresponding database PR. Check merge/approval status rather than assuming they are on main.
- Use the approved Cash SI change as a pattern for procedure calls, Oracle arrays, metadata, identifiers, output checks and tests.
- Read current source and relevant schema first. Preserve unrelated behavior.

## Investigation

1. Run `git status --short`, check current branches, commits and diffs in **both** repositories. Never overwrite unrelated work.
2. Trace existing Cash SI incoming JSON/DTO handling to the logging DAO and stored procedure.
3. Locate the analogous Portfolio and Customer DAO/service entrypoints and existing paths that may already log incoming messages.
4. Inspect the incoming-message header/detail table definitions, external-branch mappings and existing logging procedure specification/body. Verify actual parameter order, optional parameters, Oracle collection type, OUT success/error contract and transaction semantics.
5. Confirm source-system and static-type codes from the applicable configuration. Do not treat the same external system's entries for different business modules as interchangeable.
6. Determine the **authoritative Portfolio unique identifier** from the actual incoming payload, DTO and business schema. Do not invent a column or parameter name.
7. For Customer, resolve any discrepancy between Jira description and acceptance criteria about multiple upstream systems and static types. Reuse existing customer identifiers where specified; don't invent an additional field.
8. Check how previously merged/open Cash SI changes affect the baseline so no changes are duplicated or omitted.

## Implementation, after verified contracts

- Make the smallest required additions to Oracle table DDL/migration, package spec/body, Java DAO/service/Constants, and tests.
- Follow existing logging: store original JSON payload chunks in the detail collection, preserve sequence, set the correct source system, type, direction, branch, message status and identifier, and validate success/error outputs.
- Keep procedure optional parameters backward compatible; check all other callers before adding a parameter.
- Do not mix customer, portfolio and Cash SI identifiers or routing.
- Check null/blank identifiers, repeated input, invalid branch/configuration and Oracle failures.
- If a required business mapping or identifier remains unclear, report it as a blocker rather than choosing silently.

## DEV verification and safety

Use the granted DEV DB connection for **read-only** metadata and record inspection first. Do not execute real procedure calls that write data, direct DML, schema changes, commits or rollbacks without explicit approval and approved test records. Never touch UAT/PROD. Do not log credentials, customer data or unredacted payloads.

Run applicable Java compilation/unit tests, package syntax/build checks and diff validation. Clearly distinguish mocked tests from approved real DEV integration tests. Do not change unrelated files; no commit, push or PR unless requested.

## Deliverable

First return a concise, evidence-based inventory of both repositories, actual code paths, verified procedure/schema/payload identifiers, proposed minimal per-Jira file changes, tests and unanswered questions. If all contracts are verified and the task asks for implementation, proceed with the smallest safe patch. Give actual changed files, tests executed, outstanding integration work and exact blockers.
