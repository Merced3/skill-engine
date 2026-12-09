# 2026-12-08 — idempotency retention miss + re-teach (Model: Claude)

(Note: the space in this filename is a typo from the kb_append event's session field; keeping it so the event reference resolves.)

Ping slot fired rule 2 (idempotency last verified 11-28, 10 days). Question: "idempotency vs retry-safety — which is which, one sentence each?"

**Result: RETENTION MISS.** Learner: "I'm having a hard time remembering; could you tell me and remind me? Cause if you don't, what's the point in rechecking it at another time period cause I won't know it then?"

**Re-teach given:** idempotency = property of the ACTION (running it twice = running it once; the effect cannot double-land). Retry-safety = property of the EXCHANGE (caller may blindly re-ask and learn the result; receipt read, not re-execution). Hook: effect vs caller.

**Learner meta-point (valid, logged):** re-checks only measure; when knowledge is gone, the loop must re-teach first, then re-check soon after. This is consistent with the known name-production window (~48h, learner.md) — re-check owed by 12-10.

**Event:** sd/idempotency, presented, coached=true, 10d miss noted.
