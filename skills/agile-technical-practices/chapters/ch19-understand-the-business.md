# Chapter 19: Understand the Business

## Core Idea
Real mastery goes beyond code: software development is a **team activity serving the business**. Per Deming, the *system* people work in accounts for ~95% of performance. Move your focal point outward to understand the whole business (System Thinking).

## Frameworks Introduced
- **Knowledge vs Understanding** (Ackoff): knowledge answers "what" (smaller elements); understanding answers "why" (larger systems). Understanding explains knowledge — a higher abstraction level.
- **Theory of Constraints (TOC)** (Goldratt): a system's throughput is limited by its single most-limiting constraint. Five focusing steps: **Identify → Exploit → Subordinate → Elevate → Repeat.** Improving anything but the constraint is wasted effort; once removed, immediately move to the next.
- **Domain-Driven Design**: the first "D" = the **Business Domain** (not the domain model). Not Big Design Upfront; the domain model is the heart, give it the most love. **Knowledge crunching** = distilling relevant info with domain experts to build a useful model.
- **5 Whys** (Toyota/Ohno): iteratively ask "why?" to reach root cause. "Never be afraid to ask questions." The magic moment: the expert says "good question — I don't know, let me find out."
- **Impact Mapping** (Adzic): mind-map from strategic goal — **Goal (why) → Actors (who) → Impacts (how behavior changes) → Deliverables (what we build).** Prevents scope creep and over-engineering; unwinds business assumptions.
- **User Story Mapping** (Patton): visualize the user's journey; group stories into a **backbone** (narrative flow) with ribs hanging below. Recovers a holistic view of a scattered backlog.
- **EventStorming** (Brandolini): use the stream of **domain events** to discover the whole system and find bounded-context boundaries; breaks silos.
- **Business Model Canvas** (Osterwalder) / **Lean Canvas** (Maurya): one-page business snapshot; center = **value proposition**; flow of value (top, left→right) vs flow of money (bottom, right→left). Margin = revenue − cost.
- **DevOps Three Ways** (Kim et al.): **First Way** = fast left-to-right flow (Dev→Ops→customer); **Second Way** = fast right-to-left feedback (monitoring/alerting); **Third Way** = high-trust culture of experimentation + organizational learning.

## Key Concepts
- **Value stream** (Lean): end-to-end sequence of value-adding activities. Each activity raises **domain events** when relevant value is added.
- **Bounded contexts** (Evans): subsystems mapping value-stream activities. Three virtues (Tune): **Isolation, Comprehensibility (ubiquitous language), Parallelization.** Balance cohesion (don't entangle into one God context) vs coupling (don't explode dependencies).
- **Sync vs Async**: synchronous = strong coupling (≈ Connascence of Execution Order/Timing), doesn't scale; asynchronous pub/sub = decoupled, scalable, but adds infra complexity. Queries fit sync; Commands fit async fire-and-forget.
- **CQS at system level**: event = the trigger (minimal info: type + IDs); command = executed as a consequence, queries read-model via API if it needs more data.
- **Conway's Law**: systems mirror the org's communication structures — change communication first. **Bounded rationality** (Simon): keep systems/teams/stories small to stay within rational limits.
- **Sociotechnical systems**: "No amount of Agile technical practices can overcome the fundamental faults of the system."

## Anti-patterns
- Optimizing non-constraints (wasted effort).
- Treating DDD as just tactical code patterns.
- Silos that "maximize overall ignorance" in the organization.

## Key Takeaways
1. Understand the *whole business*; focus improvement on the constraint (TOC).
2. Use Impact/Story Mapping, EventStorming, 5 Whys, Canvas to crunch knowledge before building.
3. Design bounded contexts for isolation, comprehensibility, parallelization; prefer async between them.

## Connects To
- **Ch18 (BDD, knowledge crunching)**, **Ch14 (sync/async ≈ connascence)**, **Ch16 (entropy at org scale)**, **Ch20 (team & PopcornFlow/EventStorming).**
