# Proposal: Multi-Surface Architecture (Decoupled Knowledge Core)

**Status:** Draft (2026-12-06) — pending 1-week raw trial of `learnharness` before any integration code is written.

## Problem

1. **One surface is doing two conflicting jobs.** Discord excels at async, out-of-the-house spaced retrieval (pings, voice, audio lectures) — `docs/current-state.md` shows retention is working. However, Discord is slow and low-bandwidth for deep *new* learning, visual diagrams, and bridging loose `edge` nodes.
2. **Rebuilding a sit-down UI from scratch is wasted effort.** Open-source tools like `amosblomqvist/learnharness` (AGPL-3.0) already solve the sit-down teaching UX (Measure → Plan → Teach → Practice, dependency maps, confidence slider, think-out-loud reasoning, PDF/image markup, visual diagrams, and a local plugin system).
3. **Our real moat is the evidence-backed Knowledge Core, not the chat UI.** LearnHarness stores propositions and reasoning chains, not spaced-retrieval evidence or ability ratings. Skill Engine's append-only Postgres `knowledge` DB, hash-chained events, 4 recall states, and 6-level evidence ladder (`presented → recognized → recalled → explained → applied → transferred`) are what make the record honest.

## Architecture: Core vs. Surfaces

```text
                    ┌──────────────────────────────────────────┐
                    │             KNOWLEDGE CORE               │
                    │  • Append-only Postgres `knowledge` DB   │
                    │  • Single write gate: scripts/kb_append  │
                    │  • Labeling: recall states + evidence    │
                    │  • Derived views: nodes, current-state   │
                    └────────────────────┬─────────────────────┘
                                         │
          ┌──────────────────────────────┼──────────────────────────────┐
          ▼                              ▼                              ▼
┌────────────────────┐        ┌────────────────────┐        ┌────────────────────┐
│  Surface 1:        │        │  Surface 2:        │        │  Surface 3:        │
│  Discord Adapter   │        │  Sit-Down Harness  │        │  Web / Portfolio   │
│  (existing)        │        │  (learnharness)    │        │  (future, read-only)│
│                    │        │                    │        │                    │
│  • Async pings     │        │  • Deep new topics │        │  • Star-map / graph│
│  • Voice / lectures│        │  • Diagrams & PDFs │        │  • Public-safe view│
│  • Mobile retention│        │  • Bridging sessions│       │  • Never writes KB │
└────────────────────┘        └────────────────────┘        └────────────────────┘
```

### Invariants (unchanged from `CORE-CONSTRAINTS.md`)

- **`scripts/kb_append.py` remains the ONLY write path** into the `knowledge` Postgres DB.
- **Surfaces are adapters.** No surface owns the grading policy or the source of truth.
- **Privacy by default.** Any future portfolio/star-map surface reads only an explicitly curated/public projection, never the raw private evidence log.

## Validation Plan (Before Building)

1. **Week 1 — Raw trial (no code):** Install and use `amosblomqvist/learnharness` as-is for one week on a real topic (ideally a non-software or cross-disciplinary topic to test multi-disciplinary learning at the same time).
2. **Gate question:** Does a dedicated sit-down harness actually solve the "slow new learning + motivation" bottleneck?
3. **If yes:** Design a thin bridge/plugin that exports completed LearnHarness session evidence into `scripts/kb_append.py` (mapped to Skill Engine's evidence ladder and recall states), so Discord pings automatically retain what was learned in LearnHarness.
4. **If no:** Discard the integration, keep the Knowledge Core intact, and test the next surface hypothesis.
