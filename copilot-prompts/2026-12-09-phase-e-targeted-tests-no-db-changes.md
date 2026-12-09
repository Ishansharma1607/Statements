# Copilot Agent — Phase E: Targeted Test Coverage for the Minimal Java Patch

**Continue in this SAME Copilot Agent session that completed Phases B, C, and D. Do not start over or repeat the investigation.** Only the very first original session was deleted. Retain your current understanding, but verify each assertion in code.

## Goal

The existing targeted test suites ran successfully (32 + 77 + 10 = 119 tests, no failures), but the Phase D audit found that **these tests primarily exercise legacy DAO overloads with no inbound JSON, so they do not prove the newly added incoming-static logging branches**.

Write the smallest possible tests that actually enter the new Flex Customer and Portfolio logging paths, without reworking existing business logic. Preserve the already-completed Phase C/Phase D Java changes and security redactions. **Do not modify the DB repository; its current branch is unrelated and Cash SI migration ownership is blocked.**

## Safety and scope

1. Check `git status --short`, `git diff --stat`, `git diff --check`, current branch, and existing test file locations. The Java checkout was on `main`, with four unstaged changed source files; **do not reset, restore, clean, stash, switch branch, stage, commit, push, create PRs or deploy**. Do not touch or overwrite unrelated work.
2. Inspect actual existing tests and test utilities first. Prefer adding a few focused methods to established test files rather than new classes, extra production dependencies or a new mocking framework.
3. Only modify production source code if an actual identified defect prevents correct behavior; **stop and explain before such a production change**. Tests should conform to existing, verified contracts rather than forcing a speculative contract.
4. Do not alter build scripts, corporate repositories or authentication to make tests pass.
5. Do not read or expose secrets, real customer messages or personally identifiable values in test output. Use synthetic sanitized fixtures.

## Tests to add, only where practical and verifiable

### A. Raw payload forwarding
- Verify the exact synthetic inbound JSON string is forwarded by the existing processor to the approved Customer/Flex DAO overload.
- Verify the exact synthetic inbound portfolio JSON is forwarded to the approved Portfolio DAO overload.
- Do not change legacy one-argument overload behavior or reintroduce unrelated eSales forwarding.

### B. Correct approved source and static type
- Exercise at least one genuine **Flex customer** mapped-branch path and confirm the chosen source system matches the actual external-branch mapping and static type is customer.
- Exercise at least one **Portfolio** mapped-branch path and confirm the source comes from the resolved mapping and the static type is portfolio.
- Verify customer business code and portfolio code map to correct stored-procedure parameters.
- Assert the number of logging calls agrees with the **existing branch-loop semantics**, rather than assuming globally once per inbound message.
- Verify an unrelated mapped source does not trigger the new logger.

### C. Oracle caller and result handling
- With existing test infrastructure, capture and assert the generated procedure input map: static type, source, alpha branch, customer code or portfolio code, inbound direction, Oracle message array, optional parameter conventions, and error/success output handling.
- Explicitly test a missing/null payload retains prior behavior.
- If the Oracle array or `super.execute()` cannot be safely stubbed with current test facilities, **do not introduce a large refactor or mock away the behavior**. Explain the untestable boundary and propose the smallest seam, for developer review only.
- Cover procedure failures and missing output only insofar as the existing DAO's established nonfatal logging policy is verified.

### D. Existing source paths not regressed
- Existing customer-account path already logs independently. Prove, using a targeted test if feasible, that it does not receive a second logging invocation from the newly added shared helper.
- Ensure the existing eSales path still uses its original signature and does not have new static-logging side effects.
- Preserve all old test assertions; do not delete or weaken them to achieve success.

### E. Fragmentation and redaction
- Reuse existing UTF-8 fragmentation tests where sufficient; add a test only for a real coverage gap. Validate 1-based segment sequence, byte limit, and multibyte handling from existing behavior.
- If code logs or diagnostics still contain full payloads or Oracle parameter maps **introduced by this patch**, identify that as an issue; do not undertake unrelated legacy logging cleanup without permission.

## Run and verify

Run the targeted Gradle tests from Phase D and any newly added focused tests with `--rerun-tasks --no-daemon`, when authenticated access permits. Inspect fresh XML test reports and report:
- actual test counts and any skipped/failures,
- precise command and exit status,
- whether newly added tests ACTUALLY reached the new logging code,
- compiler/IDE diagnostics and `git diff --check` results.

If corporate Artifactory fails, do not claim success. Distinguish test-suite pass from end-to-end Oracle validation; Oracle package compilation and DEV deployment are still not done.

## Database dependency — report only

**Do not modify any DB files, Git branches/worktrees, or the old untracked compile log.** The Cash SI implementation is independently owned, and the previous combined migration could remove the Cash SI-owned column on rollback. A Portfolio-only DB patch must wait for the DB owner's approved Cash SI baseline and release/rollback ordering. Do not push this Java change as complete before DB contract confirmation.

## Final output

Give a concise, evidence-based summary:
1. New/modified **test files only**, test names and what each demonstrates.
2. Current Java source diff unchanged, unless a confirmed issue was reported and separately approved.
3. Focused tests actually executed and their counts/results; boundaries still untested.
4. Any unresolved Customer static-type contract or Portfolio fallback-uniqueness ambiguity.
5. Current local Git status in BOTH repos and DB dependency still blocked.

**Stop when the minimal, test-only patch and report are ready; no staging, committing, pushing, DB modifications or deployment.**
