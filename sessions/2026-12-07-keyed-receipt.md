# 2026-12-07 — keyed-receipt re-verification (Model: Claude)

Unprompted ping 12-06 (nothing due; oldest-known candidate per NEXT-BOOT fallback was idempotency, but it had been discussed that morning — picked keyed-receipt, 8 days stale instead). Learner answered 12-07.

**Question:** a charge request times out and the user retries — when is the receipt written, and what does the retry do when it finds it?

**Answer:** retry sees the saved receipt and skips re-executing (CORRECT, unaided); claimed the receipt is written *at the timeout* (WRONG — it is written before the first send). Also brought in the reconciliation job unprompted, correctly scoped (query provider by request ID: landed/pending/failed).

**Correction given:** receipt precedes the send so it survives a crash between send and timeout; otherwise the retry has nothing to consult and can double-charge.

**Event recorded:** sd/keyed-receipt, recalled, delay 8d, coached=false (retry-side unaided; timing corrected in-reply). Owes a timing re-check ~12-10.
