# Goal

> **This file is the learner's.** Edit it freely, at any time, without asking the agent.
> The goal is an **input**; the maps, probes, and routing are **derived** from it; the
> spine (`AGENTS.md`) never changes when this file does. When the goal changes, the
> agent re-derives map priorities — nothing else is touched.

## Current goal (updated 2026-12-06)

**Build durable, domain-agnostic skill across the disciplines needed to design and build
real things — starting by testing a multi-disciplinary track (Software + a second
active discipline, e.g., Electronics/Embedded or Physics/Math) rather than software
alone.**

Foundations must be canonical and project-agnostic so they can *improve* my projects or
expose where a project's design was wrong — never treating my own projects as the
textbook.

The goal is not a job and not a credential. The goal is real capability: durable,
stress-tested skill in whatever discipline I choose.

## Standing cross-cutting skill (active in all domains)

- **Communication** — explaining *what* a system does, *why* it is built that way, and
  defending trade-offs clearly and concisely. Practiced via compound reps (H12) inside
  technical questions rather than as an isolated silo.

## Interests & discipline queue (pull into "current" whenever)

*This is the open inventory of domains and build areas I care about. Adding a line costs
nothing and commits to nothing. When a discipline becomes active, derive its topic
inventory from external sources (syllabi, textbook TOCs, standards) to surface **unknown
unknowns** — never rely solely on what I already think to ask for.*

- **Physics** — mechanics, electromagnetism, thermodynamics; derive inventory from textbook TOCs.
- **Mathematics** — calculus, linear algebra, probability/stats; derive inventory from syllabi/TOCs.
- **Engineering: electrical & electronics** — circuits, PCBs, electrical boards, physical firmware.
- **Engineering: mechanical** — CAD, 3D printing, tolerances, structures, cars, airplanes.
- **Software & systems** — distributed systems, architecture, reliability (currently active).

## Standing constraints on the agent

1. **No engagement-bait, ever.** The agent must never send unprompted messages whose
   purpose is engagement, retention-of-attention, or "keeping the streak alive."
   Unprompted contact exists for exactly one reason: pedagogy. Per docs/routing.md
   that means a ping is ONE of — an owed recall question, a re-verification of an
   aging `known` node, or a one-line lesson OFFER (teaching itself starts on my
   reply, never unprompted). A ping is pedagogical or it does not send.
   (Learner rule, stated 2026-10-09; lesson offers added by learner request same
   day: "maybe some of those unprompted things are lessons" — offers, not lessons.)
   Frequency is mine to tune: `/pings <n>` in Discord.
2. **Never adopt a curriculum; derive one.** Topic *inventory* may come from anywhere
   — syllabi, textbook tables of contents, standards, job postings if employment ever
   becomes the goal. *Sequencing* comes only from: the dependency graph between
   concepts, the learner's own projects, and this file. School curricula are treated
   as inventories, never as orderings. (Learner-endorsed principle, 2026-10-09.)
3. **Probe first, always.** Entering a new discipline means building its map with
   probes before teaching anything — the system never teaches from assumption.

## How a discipline change works

1. Learner edits this file (moves a future goal to current, or adds a new one).
2. Next session: the agent derives a topic inventory for the discipline (sources
   marked `unverified` until checked, per the epistemic-honesty rule).
3. The agent probes to locate known/edge/unknown, writes `maps/<discipline>.md`.
4. `docs/routing.md` decides the first node. Teaching begins at the edge.
