# 2026-12-10 — write-boundary re-check: third miss → lesson offered (Model: Claude)

Owed check (due 12-09, asked 12-09 + re-asked twice 12-10; reconciliation re-verification from 12-08 was superseded by this due check).

**Question:** why must an invariant be enforced on every write path — what breaks if one path skips the guard?

**Answer:** "an invariant is a rule that can't be broken outside its code universe... enforced by the program, not by knowing another way. What breaks it is anything done before the write."

**Grading:** coached, partial. GOOD unaided instinct: enforcement must live in the program, not convention. MISSED (3rd time): weakest-write-path reasoning — one unguarded route (second endpoint, admin tool, migration, retry path) makes the rule optional. "Anything done before the write" is wrong: the risk is the unguarded write itself.

**Action:** correction given; per the standing missed-twice rule, LESSON OFFERED ("want a short lesson on write boundaries? reply yes"). If accepted, [lesson: start] on write boundaries. Also still owed: sd/idempotency distinction re-check (was due ~12-10, inside the 48h window — now overdue; fold into the lesson thread or next slot), sd/keyed-receipt timing, sd/atomicity membership, sd/reconciliation-job re-verification (12-08 question never answered, 11d stale).
