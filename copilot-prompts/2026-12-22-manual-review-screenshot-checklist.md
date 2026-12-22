# Manual reviewer screenshot checklist

The reviewer wants the test input JSON messages plus evidence screenshots. Customer has a full live PASS; Portfolio main persistence and nonfatal logging failure isolation passed, but Portfolio incoming-static header/fragment logging remains blocked.

Use the existing local IntelliJ runbook and final Kafka evidence file. Prioritize present-day read-only DEV SQL screenshots of the actual prior synthetic records. Give the exact runnable SQL based on confirmed table/column metadata for:
- Customer incoming-static header, narrowly filtered by the recorded static message identifier.
- Customer fragment count and sequence, without exposing the full payload.
- Customer downstream staging, filtered by the verified synthetic client key.
- Portfolio main record, filtered by the final synthetic Portfolio identifier.
- Portfolio incoming-static logging lookup/absence for that identifier and applicable time window, and the observed branch mismatch.
- Package specification/body validity and trailing parameter signature, if useful for review.

Show how to open the existing DEV connection in the IDE or approved SQL client and capture each real result with Windows Snipping Tool. Do not fabricate previous logs or screenshots. If the original application/producer logs were deleted, state that explicitly; only capture fresh listener startup and publication/consumption evidence during a separately approved, isolated live retest using valid unique synthetic identifiers and the established local configuration. Do not publish additional messages solely for screenshots without confirmation of approved routing and downstream destinations. Do not change shared offsets or database rows just to obtain evidence.

Keep the exact recovered Customer file and the clearly labeled reconstructed final Portfolio file separate. Verify fixture data is appropriate for internal sharing. Do not include credentials or real customer data in screenshot or artifact exports. Keep all evidence local or within approved corporate channels; do not upload internal files to personal repositories. Prepare a concise numbered checklist with the actual local paths and expected result for each screenshot.
