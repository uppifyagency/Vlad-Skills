# Cheatsheet — Agile Technical Practices Distilled

## The journey
First steps (Pairing, TDD) → Walking (Calisthenics, Refactoring, Smells, Doubles, Legacy) → Running (Patterns, Cohesion/Coupling, SOLID, Connascence, Simple Design) → Flying (Outside-In, BDD, Business).

## TDD loop
Red (fail for the right reason) → Green (Fake it → Obvious → Triangulate) → Refactor (Rule of Three). Assertion-first → Act → Arrange → name last. Tests are FIRST.

## Object Calisthenics (10 rules)
1 indentation level · no ELSE · wrap primitives · first-class collections · one dot/line · don't abbreviate · keep entities small · ≤2 instance vars · no getters/setters · all classes have state.

## Calisthenics rule → Code smell
| Broken rule | Smell |
|---|---|
| One indentation level | Long Method |
| No ELSE | Long Method / Duplicated Code |
| Wrap primitives | Primitive Obsession / Shotgun Surgery |
| First-class collections | Divergent Change / Large Class |
| One dot per line | Message Chains |
| Keep entities small | Large Class / Long Method / Long Param List |
| ≤2 instance variables | Large Class |
| All classes have state | Lazy Class / Middle Man / Feature Envy |

## The 4 most dangerous smells
Duplication · Primitive Obsession · Feature Envy · Message Chains.

## Coupling (best → worst)
Message → Data → Stamp → Control → External → Common → Content. (Inheritance coupling = strongest; prefer composition.)

## Method Cohesion (best → worst)
Functional → Sequential → Communicational → Procedural → Temporal → Logical → Coincidental (util/core/helper).

## SOLID++
SRP (one reason to change; no "and"/"or") · OCP (extend, don't modify; inflection point) · LSP (subtypes keep promises) · ISP (no fat interfaces) · DIP (depend on abstractions) · BAP (same abstraction level) · Least Astonishment.

## Connascence
Dimensions: **minimize Degree, maximize Locality, weaken Strength.**
Static (weak→strong): Name/Type → Meaning → Algorithm → Position.
Dynamic (weak→strong): Execution Order → Timing → Value → Identity → **Manual Task (worst)**.
Rule: refactor everything toward Connascence of Name/Type.

## Test Doubles
Stubs → Queries (Arrange). Mocks → Commands (Assert). Dummy / Fake (handmade stub) / Spy (handmade mock). Only double types you own + immediate neighbors.

## Four Elements of Simple Design (in order)
1. Passes tests → 2. Minimizes duplication → 3. Maximizes clarity → 4. Fewer elements.

## Classic vs Outside-In TDD
Classic (Chicago): mess → refactor; design in refactor; state asserts; low domain knowledge / beginners.
Outside-In (London): mocks sketch design in red; collaboration asserts; business-first; deep design skill. **Use both — context is king.**

## BDD / bug categories
Story = Title + Narrative (As a/I want/So that) + Given-When-Then scenarios.
Cat 1: code wrong (tests fix). Cat 2: requirements wrong (upstream). Cat 3: misunderstood (examples fix).
Acceptance tests: business-readable, feature-complete, fast.

## The unifying idea
Cohesion + Coupling + Connascence + SOLID + smells = one force = gauges of **System Entropy**. Rules/principles guide *before*; smells/3Cs give feedback *after*. Minimize entropy. Refactor now.

## Business (Flying)
TOC: Identify→Exploit→Subordinate→Elevate→Repeat. Impact Mapping: Goal→Actors→Impacts→Deliverables. DevOps Three Ways: flow → feedback → experimentation. Bounded contexts: isolation, comprehensibility, parallelization.
