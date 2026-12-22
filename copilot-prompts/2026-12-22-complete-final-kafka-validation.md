# Complete the final local Kafka integration checks

Continue in the existing local session and existing review branch. The full build and unit tests passed earlier; the latest live test also confirmed service startup, Kafka listener readiness and successful message delivery. Customer incoming-static header and fragment persistence passed, but downstream customer staging rejected an oversized synthetic identifier. Portfolio main processing persisted successfully while auxiliary logging rejected its branch route. Complete the outstanding checks without broadening the source changes.

1. Customer/Flex: inspect DEV metadata for the actual customer identifier length and other mandatory field constraints. Generate a valid synthetic payload from the existing approved fixtures and repeat the Kafka test using an approved isolated route. Verify the actual downstream customer staging as well as the incoming-static header, fragment sequence, payload and identifiers.

2. Portfolio: trace the inconsistency between the application branch-map procedure, external branch metadata, the Java source-system/branch mapping and the incoming-static package branch lookup. Compare actual predicate conditions, identifiers and relevant branch configuration. Establish whether this is a DEV configuration gap or an implementation defect. Prefer an existing approved route that satisfies both paths. Do not assume it is only an environment issue, and do not blindly insert/update master mapping data. Retest main Portfolio persistence plus incoming-static header/fragment persistence and the Portfolio identifier.

3. Confirm the test topics, consumer-group isolation and downstream destinations are authorized before publishing again. Use only synthetic data. Preserve evidence of unique test identifiers, broker acknowledgements and corresponding database rows without exposing credentials or full payloads.

4. Document the unrelated optional-argument wrapper correction previously made to the DEV database, including original definition, before/after state, impact and restoration plan. Inform the database owner through the established team process. Do not include that unrelated change in our review branch or automatically overwrite shared database work. Verify both package specification and body are valid and the intended logger signature is compatible.

5. Validate connection usage under controlled concurrency if an approved isolated test setup is available. Preserve the already demonstrated nonfatal Portfolio logging behavior and verify the equivalent Customer behavior. Never overload shared infrastructure or induce failures there. If runtime concurrency testing is not possible, report the unit-test evidence separately.

6. Account for the existing and new synthetic records and follow the approved DEV cleanup procedure. Do not delete unrelated rows or reset shared consumer offsets. Stop the local process and remove temporary artifacts containing configuration/secrets.

Preserve existing PRs, unrelated code and worktrees. If a source correction is genuinely required, show its root cause and minimal proposed diff before changing source. No unrelated commits, pushes, deployments or schema mutations.

Return a compact consolidated PASS/FAIL report for both current Jira flows, with evidence and explicit remaining blockers. Avoid repeating previously completed independent checks unnecessarily.
