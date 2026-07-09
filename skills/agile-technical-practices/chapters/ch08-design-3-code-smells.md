# Chapter 8: Design III — Code Smells

## Core Idea
Smells are **symptoms, not mistakes** — feedback on design decisions. Sometimes you accept a smell as a *conscious* compromise. They are the first "why" behind object-calisthenics rules.

## Frameworks Introduced
- **Design smells** (high-level, tip of the iceberg): **Rigidity, Fragility, Immobility, Viscosity, Needless Complexity, Needless Repetition, Opacity.**
- **Code smells, 5 categories** (Fowler):
  - **Bloaters**: Long Method, Large Class, Primitive Obsession, Long Parameter List, Data Clumps.
  - **Couplers**: Feature Envy, Inappropriate Intimacy, Message Chains, Middle Man.
  - **OO-abusers**: Switch Statements, Temporary Field, Refused Bequest, Alternative Classes w/ Different Interfaces.
  - **Change preventers**: Divergent Change, Shotgun Surgery, Parallel Inheritance Hierarchies.
  - **Dispensables**: Lazy Class, Data Class, Duplicated Code, Dead Code, Speculative Generality, Comments.
- **The 4 highlighted (most dangerous) smells**: **Duplication, Primitive Obsession, Feature Envy, Message Chains** — they cause many other smells; fix ASAP.
- **Long Parameter List scale**: 0=niladic (ideal), 1=monadic, 2=dyadic, 3=triadic (debatable), >3=polyadic (avoid).

## Key Concepts
- **Primitive Obsession** → leads to Shotgun Surgery; cure by wrapping primitives (makes wrong state non-compilable).
- **Feature Envy** → behavior should live close to the state it uses; the envied class is usually a Lazy/Data Class.
- **Message Chains** (= Law of Demeter violation): "only play with toys you own, build, or are given."
- **Calisthenics → smell mapping**: each broken rule produces a predictable smell (see cheatsheet).

## Reference Tables — Law of Demeter checklist
Send messages only to: itself; objects in its own/superclass attributes; objects passed as parameters; objects it creates; objects in globals (we don't use globals 🙂).

## Anti-patterns
- Treating smells as mistakes to eliminate blindly rather than conscious compromises.
- Ignoring the 4 highlighted smells (they cascade).

## Key Takeaways
1. Smells are feedback, not failures — make conscious compromises.
2. Attack Duplication, Primitive Obsession, Feature Envy, Message Chains first.
3. Broken calisthenics rules map directly to specific smells.

## Connects To
- **Ch6 (calisthenics)**, **Ch12 (Cohesion/Coupling indicators)**, **Ch7 (refactor to fix smells)**.
