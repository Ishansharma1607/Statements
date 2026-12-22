# Recover the actual test messages and prepare reviewer screenshots

The reviewer requested the Kafka messages used in the previous live Customer/Flex and Portfolio tests, and screenshots after validation.

Prioritize this immediately:
1. Recover the exact synthetic JSON payloads actually published in the previous run. Inspect existing local evidence, session history and surviving artifacts. For Customer, use an authorized narrowly filtered read-only query to retrieve the persisted message fragments in sequence if needed. For Portfolio, check the original producer/test fixtures, logs and session history since auxiliary logging did not persist in the previous attempt.
2. Do not invent payloads or present reconstructed fixtures as exact originals. If an original cannot be recovered, state that clearly and separately provide the closest reproducible synthetic fixture derived from verified repository schema and earlier inputs. Distinguish initial failed attempts from subsequent retries.
3. Save each recovered or accurately labeled reconstructed payload as a separate local JSON artifact, outside the tracked source tree. Give me the exact paths and concise instructions for sharing them through the approved corporate channel. Do not include credentials or real customer data. Do not upload internal messages to personal repositories or services.
4. Prepare genuine redacted screenshots of the existing evidence if available: both listener readiness messages, broker acknowledgements, correlated processing logs, Customer header and fragment records, and Portfolio main processing records. Clearly label any missing evidence and failed checks. Do not fabricate screenshots.
5. Do not publish new messages, modify databases or change source solely to recover prior evidence. If additional screenshots require a new run, capture them during the already requested final validation only after the test route is approved.
6. Preserve the manual IntelliJ runbook and final validation requirements from the preceding prompt. Keep future approved test payloads and redacted evidence available locally rather than deleting them before reviewer handoff.
