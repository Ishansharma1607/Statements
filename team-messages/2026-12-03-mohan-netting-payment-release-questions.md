# Message to Mohan — Netting Payment Release Scheduler

**Drafted:** 3 December 2026  
**Status:** Draft — not sent to Mohan

Hi Mohan, I've checked the existing PaymentReleaseProcessor and the Netting payment release stored procedure.

The Netting procedure picks up eligible messages and moves them to status 9 before returning them.

I just need a few confirmations before implementing:

1. Should successful Netting payment transmission update the status to 1?
2. If downstream transmission fails, what status should we assign to the message currently at status 9?
3. Should we support all existing MM payment routing options, or only specific Netting routes/message types?
4. Which business-object ID should we use for the new scheduler?

I'll follow the existing PaymentReleaseProcessor logic and reuse the current utilities wherever possible.
