# Chapter 12: Design V — Cohesion and Coupling

## Core Idea
"Coupling: if I change A, I must change B. Cohesion: coupling *within* an element" (Kent Beck). Aim for **low coupling, high cohesion** — but "as low/high as possible, *but not lower/higher*." They are, in truth, the same force (→ Ch16).

## Frameworks Introduced
- **Coupling** = interdependence between components. High-coupling smells: Divergent Change, Feature Envy, Inappropriate Intimacy, Message Chains, Middle Man, Shotgun Surgery.
  - **Interaction Coupling** (ranked best→worst): **Message** (share only a message) → **Data** (share via parameters) → **Stamp** (share a data structure) → **Control** (one controls another's flow) → **External** (shared format/protocol) → **Common** (shared global data) → **Content** (depend on internals — worst, can mutate another's data).
  - **Inheritance Coupling** — strongest; subclass binds completely to superclass. Use inheritance only for generalization/specialization ("is-a-kind-of"); otherwise prefer **composition over inheritance**.
- **Cohesion** = how strongly a module's responsibilities belong together. Low-cohesion smells: Data Class, Lazy Class, Middle Man, Primitive Obsession, Shotgun Surgery. Also: static methods, helper classes, junk-drawer packages (util/core/helper).
  - **Class Cohesion** (best→worst): Ideal → Mixed-Role → Mixed-Domain → Mixed-Instance.
  - **Method Cohesion** (best→worst): **Functional** → Sequential → Communicational/Informational → Procedural → Temporal → Logical → **Coincidental** (worst: util/core/helper).
- **Law of Demeter** (limits coupling locality): a method may call methods on itself, its attributes, its parameters, objects it creates, globals.

## Key Concepts
- **Method Coupling Premises**: number/kind of parameters impacts coupling; Law of Demeter keeps FanIn/FanOut impact low, making Message Coupling effective.
- **Too much cohesion is bad too**: God Class. Over-cohesion smells: Data Clumps, Divergent Change, Duplication, Large Class, Long Method, Long Parameter List.
- **When to refactor (extended)**: also when code has low cohesion or high coupling.

## Anti-patterns
- Content Coupling (touching another component's internals).
- Deep inheritance chains used just to reuse code/state.
- Junk-drawer modules (util/core/helper) = coincidental cohesion.

## Key Takeaways
1. Prefer Message/Data coupling; avoid Common/Content.
2. Strive for Functional method cohesion; avoid Coincidental.
3. Composition over inheritance unless it's a true "is-a-kind-of."

## Connects To
- **Ch8 (smells as indicators)**, **Ch13 (SRP = cohesion)**, **Ch14 (Connascence generalizes both)**, **Ch16 (same force).**
