# Patterns & Techniques

## Red → Green → Refactor (Classic TDD)
**When**: writing any new behavior. **How**: one failing test (fail for the right reason) → simplest code to pass (Fake it / Obvious / Triangulate) → refactor on Rule of Three. **Trade-offs**: discipline cost; pays off in design feedback + safety net. (Ch3)

## Triangulation
**When**: introducing new/generic behavior. **How**: add a more specific test that forces the code to generalize. (Ch3)

## Assertion-First (work backward)
**When**: every unit test, esp. when test naming blocks you. **How**: write assertion → Act → Arrange → name last. (Ch4)

## Transformation Priority Premise
**When**: deciding *how* to make a test pass. **How**: pick the highest (simplest) applicable transformation; move down the table only when forced; mutation last. **Trade-offs**: keeps complexity/entropy low; needs practice to internalize. (Ch5)

## Object Calisthenics
**When**: training OO design / refactoring toward better structure. **How**: apply the 10 rules strictly. **Trade-offs**: frustrating at first; high design payoff. (Ch6)

## Five Atomic Refactors
**When**: changing design safely. **How**: Rename, Extract, Inline, Move, Safe Delete — chain them via the IDE, staying green. (Ch7)

## Readability-First Refactoring (80/20)
**When**: any refactor. **How**: Format → Rename → Remove → Extract → Reorder → Change design. 80% of value is readability. (Ch7)

## Parallel Change (Expand-Migrate-Contract)
**When**: a breaking change must stay green. **How**: add new code beside old (Expand) → point clients to new (Migrate) → delete old + tests (Contract). (Ch7)

## Stubs for Queries, Mocks for Commands (CQS)
**When**: designing with Test Doubles. **How**: stub query collaborators in Arrange; mock command collaborators in Assert. **Trade-offs**: over-verification → fragile tests. (Ch9)

## Inheritance Seam (legacy)
**When**: breaking a static/local dependency with minimal prod-code change. **How**: extract `protected virtual` method → subclass + override in tests → test via subclass. (Ch10)

## Characterization Tests
**When**: you must understand legacy code deeply. **How**: assert-known-to-fail → let failure reveal actual behavior → expect it → repeat per degree of freedom → name by business behavior. (Ch10)

## Golden Master / Approval Tests
**When**: legacy with clear I/O, superficial understanding OK. **How**: capture input→output to files, assert equality, mutate to verify. (Ch10)

## Refactor to Patterns
**When**: context fits a known pattern. **How**: derive the pattern from functional context; never leak the pattern name into code. **Trade-offs**: avoid the Golden Hammer. (Ch11)

## Make Invalid State Unrepresentable
**When**: Connascence of Value / validation pressure. **How**: use types/enums so bad state won't compile, or validate early in the constructor; calculate dependent values instead of storing them (Triangle). (Ch6, Ch14)

## Chained Interface Segregation for Execution Order
**When**: Connascence of Execution Order must exist (Builder). **How**: split the interface so each method returns the next required interface, forcing the call sequence. (Ch14)

## Event-Driven Awaiter (vs Sleep)
**When**: Connascence of Timing in async tests. **How**: fire an event on completion; hook an awaiter with timeout instead of `Thread.Sleep`. (Ch14)

## OCP via Extracted Variation Point
**When**: a class keeps growing methods for each new variant. **How**: extract the point of variation into an interface, inject the concrete; add behavior by plugging new implementations. Use Rule of Three first. (Ch13)

## Dependency Inversion
**When**: high-level module depends on low-level details. **How**: introduce an abstraction both depend on; the interface attracts dependency arrows. (Ch13)

## Double-Loop TDD (Outside-In)
**When**: starting a feature business-first. **How**: failing acceptance test (outer) → unit-test Red-Green-Refactor (inner) until acceptance passes; mocks sketch collaborators in the red phase. (Ch17)

## Walking Skeleton
**When**: greenfield, esp. distributed systems. **How**: build the thinnest end-to-end slice linking main components first, to face infra pain early. (Ch18)

## Three Amigos + Specification by Example
**When**: defining a story. **How**: PO/BA + dev + tester write Given-When-Then acceptance criteria using concrete examples, just-in-time. (Ch18)

## Five Whys
**When**: root-causing a problem or requirement. **How**: ask "why?" iteratively until the root (or "I don't know — let me find out") surfaces. (Ch19)

## Theory of Constraints (5 focusing steps)
**When**: improving a system/value stream. **How**: Identify → Exploit → Subordinate → Elevate → Repeat. Only the constraint matters. (Ch19)

## PopcornFlow (POPCORN)
**When**: driving continuous change/experimentation. **How**: Problems → Options → Possible experiments → Committed → Ongoing → Review → Next; small bets, learn fast. (Ch20)
