# Cash SI Java review note

**Draft — not sent**

Hi, I noticed a parameter-order mismatch in the pending Cash SI Java PR. The DB procedure expects `p_msgtimestamp` before `p_cash_si_id`, but the Java stored-procedure declaration skips `p_msgtimestamp` and declares `p_cash_si_id` in its position. Could you please check this during review?
