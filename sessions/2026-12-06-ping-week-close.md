# Ping-week close — 2026-11-28..2026-12-06

Model: Claude. All interactions were unprompted Discord ping slots + learner replies; no full lesson. One outstanding question at a time; re-asks used per cadence rules.

## Evidence recorded (events, all via kb_append)

Unaided recall wins: sd/idempotency (6d, 11-28); sd/timeout-unknown-state (7d, 11-29); sd/atomicity (5d, 11-29); sd/jitter (4d, 11-30); sd/thundering-herd (5d, 12-01); sd/state-machine (5d, 12-01); sd/backoff (5d, 12-01); sd/crash-window window-2 correction RETAINED (6d, 12-04 — chose prefer-loss, the 11-28 fix held); sd/purpose-of-tests (9d, 12-06).

Coached / misses: sd/write-boundary every-path half missed TWICE (11-29 coached with refund-script example; 12-05 learner asked for aid, re-taught same scenario). sd/invariant rule-vs-mechanism RETENTION MISS at 6d (12-03, 'I do not remember') — re-taught; re-check owed ~12-06/07. sd/backoff framing drifted toward adaptive-probing ('check, then less') — sharpened in-reply 12-01.

## Notable

- The 11-28 crash-window correction (prefer-loss in window 2) survived 6 days unaided — corrections CAN stick, including multi-branch failure-mode reasoning.
- The write-boundary every-path half has now failed three times total across pings; scenario re-teach is not sticking. Decision logged: next miss → short lesson offer, not another ping re-teach.
- Ping cadence: learner answered roughly one question per day; multi-day re-ask latency on some slots (invariant question went 4 days unanswered before the miss was confessed).
- Owed: sd/invariant re-check (due ~12-06, overdue after today), sd/write-boundary every-path ~12-09.
- NEXT-BOOT.md files could not be renamed via shell (read-only except kb CLIs); overwrote with CONSUMED marker instead — flag for runtime docs if needed.
