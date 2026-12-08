# 2026-12-07 — atomicity re-verification (Model: Claude)

Unprompted ping (nothing due; rule 2 — node last touched 11-29, 8 days). Re-asked once after one unanswered slot.

**Question:** how do you decide which writes belong inside one atomic unit, and where does the boundary sit relative to the point of no return?

**Answer:** point of no return = "when you start the call to send to an outside application... you don't control" (CORRECT, unaided). Membership criterion = "if you can prefer loss or duplication on the action after said atomic write" (OFF-TARGET — that's crash-window boundary PLACEMENT, not membership).

**Correction given:** membership is decided by invariants — if a crash between two writes leaves the state lying (debit without credit), they belong in one unit. Placement vs membership conflation is now a named weak edge (cf. learner.md pattern: re-anchors on adjacent machinery when the named distinction is fuzzy).

**Event:** sd/atomicity, recalled, coached=true, 8d. Re-check the membership criterion in ~4-5 days (fold into a future ping: "two writes, crash between them — same unit or not, how do you know?").
