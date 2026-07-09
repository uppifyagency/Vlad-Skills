# Chapter 7: Design II — Refactoring

## Core Idea
Refactoring is **changing the design without changing behavior** — and it can only happen while tests are passing all the time. It's not "bring the bulldozer"; it's a safe, efficient choreography to move from design A to design B. Duplication is just a symptom; refactoring is mainly about *finding and shaping abstractions*.

## Frameworks Introduced
- **Five atomic refactors**: Rename, Extract, Inline (inverse of extract), Move, Safe Delete.
- **Refactor 80-20 rule**: 80% of refactoring value comes from **readability/understandability**, 20% from design changes. Refactor readability *before* design.
- **Refactoring guidelines / checklist** (readability sequence): Format → Rename → Remove (dead code, comments) → Extract (constants, conditionals) → Reorder (scope) → Change design (extract private methods, early return, encapsulate, remove duplication).
- **Parallel Change (Expand → Migrate → Contract)** (Joshua Kerievsky): implement breaking changes while staying green.
  - **Expand** — add new code/methods alongside old (don't modify existing); duplicate tests onto new code.
  - **Migrate** — deprecate old, point clients to new.
  - **Contract** — remove old code and its tests once all clients migrated.

## Key Concepts
- **Stay in the green**: if a test breaks during refactoring, undo, go back to green, start over. Don't stubbornly fix-forward.
- **Don't refactor untested code**: add behavior tests first (→ Ch10 legacy code).
- **Commit often**: refactoring = small experiments you can roll back.
- **When to refactor (so far)**: on duplication (Rule of Three / DRY) and on any broken object-calisthenics rule.
- **IDE agility**: learn shortcuts; trust automated refactors to chain moves safely.

## Code Examples
```
// Express intent: extract a named conditional
if (number % 3 == 0 && number % 5 == 0)  →  if (isDivisibleByThreeAndFive(number))
```
- **Demonstrates**: readability-first refactoring (naming over cleverness).

## Anti-patterns
- "Bulldozer" refactoring with hundreds of tests red while you rearrange.
- Refactoring code with no test coverage.
- Chasing design changes before fixing readability.

## Key Takeaways
1. Refactor = change design, keep behavior, stay green the whole time.
2. Readability first (80/20); use the five atomic refactors and the IDE.
3. Parallel Change makes breaking changes safe.

## Connects To
- **Ch3 (Rule of Three)**, **Ch8 (smells as refactor triggers)**, **Ch10 (legacy)**.
