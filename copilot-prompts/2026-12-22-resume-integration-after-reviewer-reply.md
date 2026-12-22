# Resume local integration verification after reviewer response

HOLD: Do not execute this prompt until I provide the reviewer's reply or explicitly instruct you to resume. Use her response and the existing session context.

The documented JVM configuration issue has been corrected. Oracle connectivity and read-only Kafka metadata checks passed. The subsequent startup attempt failed at an existing Cash SI converter bean whose XML declaration appears incompatible with its constructor. DEV database metadata also shows an invalid incoming-static package body and a logging procedure that lacks the new trailing Portfolio argument. Live Kafka and persistence testing have not been performed.

1. Compare the Cash SI converter and its XML bean configuration against the current main baseline and the existing review branch. Establish whether the constructor issue predates our changes. Check the documented local run configuration and the reviewer's guidance for correct wiring. Prefer an approved local-only configuration workaround. Do not change unrelated Cash SI production code or bypass business dependencies required for testing.

2. Use the approved DEV database skill/access to investigate the invalid package body and retrieve actual compilation diagnostics. Check package and table metadata against the standalone database branch and verify the trailing positional argument contract. Absence of visible compiler errors is not proof of valid compilation.

3. If permitted in the intended DEV test schema, validate the standalone migration and compile the package specification/body using the established team process. Before any schema change, verify target identity, preserve the current definitions, check for other developers' changes, and establish restoration/rollback and dependent-object impact. Do not overwrite shared work or apply an unapproved change merely to make the test pass. If a safe authorized target is unavailable, report that exact dependency.

4. Retry local service startup using the already supplied configuration and correct JVM options. Verify the application's data source, listening port and health. Keep secrets and local files out of tracked source and evidence.

5. Use the reviewer-confirmed approved test topic, isolated consumer group, synthetic sample messages and downstream test route. Verify both current Customer/Flex and Portfolio flows via the actual local Kafka listener, including normal processing and incoming-static header/fragment persistence. Ensure compatibility with the database contract before invoking it. Do not publish to or join an unapproved shared route.

6. Verify connection reuse and failure isolation where safe in an isolated test environment. Never induce failures on shared infrastructure. Distinguish unit-test evidence from live observations.

Preserve both existing PRs, existing legacy processing and unrelated worktrees. No unrelated source changes, commits, pushes or deployments. Continue independent authorized checks efficiently after resuming. Provide one concise evidence report with the startup result, database status/signature, each Kafka flow, relevant persistence evidence and precise remaining blockers. Mark all unexecuted checks explicitly.
