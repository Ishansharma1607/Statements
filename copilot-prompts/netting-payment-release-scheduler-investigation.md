# Copilot Agent Prompt — Netting Payment Release Scheduler

You are my Java backend implementation agent. Work in the currently opened engine repository and the related database repository if available. This is a new payment-release scheduler task, separate from an already completed GI release scheduler.

## Goal

Design a Netting Payment Release Scheduler to release payment messages already generated for Netting parents but not yet transmitted downstream. Use the existing PaymentReleaseProcess or PaymentReleaseProcessor implementation as a reference; verify the actual class name.

First investigate the code and database procedure. **Do not edit production code until the procedure signature and reference flow have been verified.**

## Step 1 — Existing reference scheduler

Locate the payment-release processor and inspect:
- Parent processor and lifecycle (constructor, initialize, validate, process, scheduling).
- Eligible messages and payment statuses, selection logic and business rules.
- All stored-procedure calls: names, parameter order, outputs and error handling.
- Cursor-to-DTO mapping and existing payment DTOs.
- Downstream routing, queues, MQ headers and publishing logic.
- Status updates, batch processing, failures, retry and idempotency behavior.
- Transaction and auto-commit boundaries, including duplicate-publish risk.
- Spring Batch XML job/step/tasklet registrations and relevant unit tests.

Use exact repository paths, methods and snippets in the findings. Do not assume GI release behavior applies to payment release.

## Step 2 — Netting payment-release database procedure

In the associated database repository, find the Netting payment release scheduler procedure within the Netting management package. Inspect the latest available specification and body.

Confirm:
1. Exact qualified procedure name and every IN/OUT parameter in order (including defaults).
2. Cursor, Oracle array or flag result contracts and JDBC mapping.
3. Source tables, eligible statuses, filters, modules, destination partners and messages.
4. Whether retrieval changes status or commits before downstream publishing.
5. Required post-release updates and returned success/count/error values.
6. Whether existing DTOs, publishers and utilities support the database contract.
7. MQ/DB failure recovery, duplicates and messages stranded in intermediate states.

Never invent package names, parameter lists, statuses, IDs, or queue configuration if the source is unavailable. Identify the evidence needed instead.

## Step 3 — Minimal architecture and configuration plan

Compare the reference processor with the Netting requirement. Identify existing framework pieces to reuse unchanged and only truly Netting-specific additions. Examine scheduler business-object ID and database scheduler mapping availability; never invent an ID.

Before coding, report:
1. Proposed new Java class and file path.
2. Reference class/methods and exact differences.
3. Verified DB procedure signature and Java invocation.
4. End-to-end success, no-record, MQ-failure and DB-failure flows.
5. Required Spring Batch XML registrations.
6. Existing DTO/utility reuse and any proven incompatibilities.
7. Unit and DEV integration test cases.
8. Retry, transaction and duplicate-message risks.
9. Exact minimal file-by-file implementation plan.
10. Questions or external dependencies blocking implementation.

## Restrictions

Follow the existing scheduler architecture and team coding conventions. Avoid unrelated refactors, changing the existing GI scheduler, shared utilities or database procedures without confirmed need. Preserve unrelated local changes. Do not commit, push, open a PR or deploy. **Stop after the investigation report and implementation plan.**
