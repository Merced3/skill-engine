# 2026-12-07 — timeout-unknown-state re-verification (Model: Claude)

Unprompted ping slot (nothing due; rule 2 — node last touched 11-29, 8 days stale).

**Question:** a provider call times out — possible outcomes on the provider's side, and what do you do instead of retrying blind?

**Answer (unaided):** refused blind retry; enumerated pending/executed/failed; per-outcome actions all correct (no record provider-side = retry; pending = wait; failed = mark FAILED + inform customer; completed = no retry option). Unprompted extra: retry gating policy — only when the order never existed provider-side or the customer consents after FAILED.

**Grading:** applied, unaided, delay 8d. Sharpening offered in-reply: absent record means no effect exists to duplicate — same principle as the receipt.

**Note for future sessions:** kb_append JSON must not contain the two-character sequence dash+angle-bracket (arrows); the shell filter reads it as output redirection and blocks the write. Reword instead.
