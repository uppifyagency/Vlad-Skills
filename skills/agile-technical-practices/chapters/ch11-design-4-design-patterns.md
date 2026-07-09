# Chapter 11: Design IV — Design Patterns

## Core Idea
Patterns are "common solutions to common problems." Their real value is the **problems they solve** and the shared **vocabulary** — not memorized solutions. Remember the *problem*, not the implementation. Patterns fit the Rules→Principles→Values lens: memorizing them is learning rules; mastering the principles lets them emerge naturally.

## Frameworks Introduced
- **Advantages**: a catalogue of solved recurring problems; a vocabulary for discussing implementations; quick reference; based on accepted design principles.
- **Pitfalls**: rarely apply out-of-the-box (must be shaped); fail to express business/domain concepts (focus on implementation, not behavior).
- **Quick reference catalogue** (problem → solution):
  - **Creational**: Abstract Factory (families of objects), Factory Method (subclass decides instantiation), Builder (multi-step construction).
  - **Behavioral**: Strategy (interchangeable algorithms), Template Method (defer steps to subclasses), Command (encapsulate a call as an object), Observer (one-to-many notification), State (alter behavior on state change), Chain of Responsibility, Visitor (new ops on existing structure), Iterator, Mediator, Memento.
  - **Structural**: Proxy (control access), Adapter (right logic, wrong interface), Decorator (dynamic responsibilities), Facade (unified interface), Composite (part-whole trees).

## Key Concepts
- **Design Pattern Golden Hammer / Obsession**: overengineering by applying patterns "by the book." (At OOPSLA 1999 the Gang of Four were "mock-tried" for deluding people.)
- **Don't leak the pattern name into code**: name for business behavior, not "VisitorAbstractFactoryCommand."
- **Refactor to patterns**: derive the pattern from functional context, don't force it.

## Anti-patterns
- Applying patterns everywhere (Pattern Obsession).
- Naming classes after patterns instead of behavior.

## Key Takeaways
1. Learn the *problems* patterns solve, not just the solutions.
2. Patterns are vocabulary + inspiration; shape them to context.
3. Resist the Golden Hammer; refactor *to* patterns when justified.

## Connects To
- **Ch1 (Rules→Principles→Values)**, **Ch7 (refactor to patterns)**, **Ch13 (SOLID underpins many patterns)**.
