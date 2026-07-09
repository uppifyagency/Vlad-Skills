# Chapter 13: Design VI — SOLID Principles++

## Core Idea
SOLID plus two extra principles. These are *guidance before* you write code (smells/cohesion/coupling/connascence give feedback *after*).

## Frameworks Introduced
- **S — Single Responsibility Principle (SRP)**: a class has one responsibility, one reason to change. "Gather things that change for the same reason; separate those that change for different reasons." Heuristic: describe the class without "and"/"or." (SRP is Cohesion applied.)
- **O — Open/Closed Principle (OCP)**: open for extension, closed for modification. Identify points of predicted variation, extract a stable interface; add behavior by plugging in new concrete implementations.
  - **Inflection point**: balance between **YAGNI** and **plugin-ability** (opposing forces) — max investment in flexibility worth making now. Use Rule of Three before refactoring to OCP.
- **L — Liskov Substitution Principle (LSP)**: subtypes must keep the promises of their base type (behavior, not structure). Design-by-contract: preconditions can't be more restrictive, postconditions can't be less restrictive, invariants preserved. Don't throw new exception types from derived classes. (Rectangle/Square, Oven/Microwave violate it.) → favors composition over inheritance.
- **I — Interface Segregation Principle (ISP)**: clients shouldn't depend on interfaces they don't use. Split fat interfaces by functionality. (Adding `RefillElectricity` to `IAmACar` forces a Refused Bequest — segregate into `IUseGasoline`/`IUseElectricity`.)
- **D — Dependency Inversion Principle (DIP)**: high-level and low-level modules both depend on **abstractions**; abstractions don't depend on details. Introduce an interface that *attracts the dependency arrows*.
- **Balanced Abstraction Principle (BAP)** (Mancuso): all constructs grouped under a higher construct should be at the *same level of abstraction* (all statements in a method, all public methods in a class, etc.). `year % 4 == 0` vs `year.IsMultipleOf(100)` mix levels.
- **Principle of Least Astonishment (WTF principle)**: design should match the reader's mental model; naming must be coherent with behavior (a `Multiply` that adds is a violation).

## Code Examples
```
// ISP: segregate so no NotImplementedException
interface IAmACar { void GoTo(Location l); int CurrentMileage(); }
interface IUseGasoline : IAmACar { void RefillGasoline(int g); }
interface IUseElectricity : IAmACar { void RefillElectricity(decimal kw); }
```

## Anti-patterns
- Inheriting to gain access to state/behavior (Person extends Wallet) — breaks "is-a."
- Over-engineering variation points beyond the inflection point.

## Key Takeaways
1. SRP ≈ cohesion; OCP ≈ SRP at a higher abstraction level.
2. LSP is about behavior; ISP and DIP both push toward small, abstract interfaces.
3. BAP + Least Astonishment keep code clear and unsurprising.

## Connects To
- **Ch12 (cohesion/coupling)**, **Ch14 (connascence)**, **Ch16 (the 3 Cs unified).**
