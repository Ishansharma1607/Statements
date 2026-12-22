# Follow-up — fix local startup and complete Kafka verification

Continue the existing task in the same local session and on the existing review branch. The connection-management and nonfatal logging changes are already implemented, pushed and covered by passing unit tests and a full build. Do not repeat that implementation or create another branch.

The latest attempt established broker connectivity and read-only topic metadata access, but application startup failed because the data source factory returned null. No live message processing or database persistence was tested.

## 1. Resolve the startup failure first

- I already provided the reviewer’s local configuration in this session. Find and reuse that supplied configuration and the approved local setup; do not assume the tracked template is the only available configuration. Report only genuinely missing inputs.
- Read the repository README, local IDE run configuration, build configuration and application configuration-loading code. Determine the exact working directory, profile, module and environment settings and property-source precedence.
- Where the application expects JVM system properties, supply them as JVM options before the main class or `-jar`, or through the documented IDE/Gradle JVM option mechanism. Do not substitute environment variables or application arguments for those properties without verifying that the code supports them.
- Trace the data source factory to the actual underlying failure, including any caught or suppressed exception. Distinguish missing properties, secret resolution/decryption, authentication, driver, connectivity and initialization failures. Capture the first meaningful exception with sensitive values redacted.
- Use the existing approved DEV database connection skill or documented local access mechanism to verify connectivity and read-only metadata. Check that the intended runtime database, schema and authentication configuration match the authorized test environment. A successful separate database connection alone does not prove the application data source works.
- Resolve certificate and truststore paths from the actual checkout and local configuration. Reuse appropriate repository-provided truststores and approved local credentials. Do not reuse another employee’s private identity or key material, weaken TLS verification, expose credentials, or put secrets into tracked files, chat, logs or command-line history.
- Determine which messaging services are required for startup and the two flows. Apply only documented, local-only listener settings that prevent unintended consumption or side effects. Preserve the real business dependencies needed for the test.

## 2. Retry and prove local startup

- Use the verified local launch configuration and an authorized non-production target. Before starting, ensure that listeners cannot inadvertently join shared application groups or process unrelated messages.
- Verify successful Spring startup, the configured listening port, relevant health checks and successful application data source initialization.
- If startup still fails, continue diagnosing independent configuration errors rather than stopping at the first generic Spring exception. Report the exact remaining prerequisite only when it cannot be obtained through the supplied config, repository instructions or approved tooling.
- Do not modify production source, tracked configuration or shared database objects to work around a local configuration issue. If a genuine source defect is discovered, report it separately with evidence.

## 3. Complete the requested service test through Kafka

- Use an explicitly approved isolated non-production test topic/group and synthetic payloads. Confirm the route, offsets, listener mapping and downstream test destinations before any send or consumption. Broker metadata access and a different group ID do not by themselves establish approval to use a shared topic.
- Exercise both current Jira flows through the real local Kafka listener, using the actual supported message schema and routing. Verify normal business processing, auxiliary incoming-message logging, and persisted header/fragment mapping with narrow read-only database queries.
- Validate the database package signature and relevant schema metadata first. If the target does not contain the needed compatible database changes, report that dependency; do not apply shared database DDL or overwrite someone else’s work.
- Where safely supported in an isolated local test, exercise concurrent messages and an auxiliary logger failure. Verify that the new logging path does not hold an unnecessary second pooled connection and that logging failure does not interrupt normal processing. Never induce failures on a shared system. Distinguish existing unit-test evidence from live results.
- If a test route or payload approval is genuinely missing, finish independent startup/database validation and request only the exact missing test input in one consolidated message. Do not publish to shared topics, reset offsets, use production, or perform unauthorized database mutations.

## Completion report

Provide one concise report with the checked-out branch/commit, local launch result, actual original startup root cause, redacted configuration correction, database connectivity/signature result, Kafka test outcome for each flow, normal-flow and failure-isolation evidence, and any precise remaining blocker. Mark unexecuted checks explicitly. Keep logs/evidence outside tracked source and redact secrets and sensitive payloads.

No new source changes, commits, pushes, deployments, unrelated worktree changes or additional review branches are authorized by this follow-up. Work efficiently using the existing context and avoid repeated questions about configuration already provided.
