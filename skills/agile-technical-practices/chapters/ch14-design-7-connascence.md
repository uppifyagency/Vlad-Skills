# Chapter 14: Design VII — Connascence

## Core Idea
Connascence (co + nascence = "born together") — two elements are connascent if changing one requires changing the other for the system to keep working. Weirich called it "The Grand Unified Theory of Software Development": it **generalizes Cohesion and Coupling** into one taxonomy. Refactor toward weaker, more local, lower-degree forms.

## Frameworks Introduced
- **Three dimensions** (measure every case):
  - **Degree** — size of impact (number of occurrences/entities). Aim for minimal degree.
  - **Locality** — closeness of affected entities (in abstraction). Closer = more acceptable (→ cohesion). Far apart = design/architecture pitfall.
  - **Strength** — likelihood + cost of compensating change. Use only the weakest forms.
- **Static connascence** (visible in source, weak→strong):
  - **Name (CoN)** & **Type (CoT)** — the "good" kinds; reduce all others to these.
  - **Meaning/Convention (CoM)** — agree on magic values; fix with constants.
  - **Position (CoP)** — order of args/tuple elements; strongest static form. Fix with named params / custom types / Builder. Often = Primitive Obsession.
  - **Algorithm (CoA)** — agree on an algorithm (e.g. checksum); fix by encapsulating it once (= Divergent Change if duplicated).
- **Dynamic connascence** (runtime, weak→strong):
  - **Execution Order (CoEO)** — must call methods in a certain order; hide/enforce inside; the Builder pattern uses it elegantly via **chained Interface Segregation**.
  - **Timing (CoTm)** — success depends on *when* calls occur (race conditions, Sleep/Wait). Avoid; replace arbitrary waits with events/awaiters.
  - **Value (CoV)** — values have an intrinsic validity relation (Time 27:76:82, Triangle sides). Fix by **making invalid state unrepresentable** or validating early in the constructor.
  - **Identity (CoI)** — must reference exactly one instance (shared GlobalCounter). Strongest in-code form; rarely a good idea in distributed systems.
  - **Manual Task (CoMT)** — the **worst** kind: a code change requires a manual config/deploy-script step. Locality so far it's invisible. Automate it (self-configuring services).

## Mental Models
- Always refactor static connascence back toward **Name/Type**.
- The further the locality, the more dangerous — manual tasks are the extreme (against the whole point of CI/DevOps).

## Anti-patterns
- Positional tuples in public method signatures (`Tuple<Order, bool, int, datetime,...>`).
- `Thread.Sleep(1000)` in tests (CoTm) instead of event-driven awaiters.
- Hidden deployment/config steps connascent with code changes.

## Key Takeaways
1. Minimize degree, maximize locality, weaken strength.
2. Convert any connascence toward Connascence of Name/Type.
3. Manual-Task connascence is worst — automate it away.

## Connects To
- **Ch12 (generalizes cohesion/coupling)**, **Ch6 (make invalid state unrepresentable)**, **Ch16 (the 3 Cs)**, **Ch19 (sync/async ≈ CoEO/CoTm).**
