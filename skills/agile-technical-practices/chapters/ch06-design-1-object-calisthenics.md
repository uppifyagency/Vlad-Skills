# Chapter 6: Design I — Object Calisthenics

## Core Idea
Object Calisthenics is a ruleset that improves design **by removing, not adding** — a set of constraints on what you *cannot* do. Strict practice forces a different way of thinking about OO design. (TDD alone is not enough; DRY alone is not enough.)

## Frameworks Introduced
- **The 10 rules** (be strict — no exceptions while learning):
  1. Only one level of indentation per method.
  2. Don't use the ELSE keyword.
  3. Wrap all primitives and strings (in classes).
  4. First-class collections (wrap collections in classes).
  5. One dot per line.
  6. Don't abbreviate.
  7. Keep all entities small (≈10 files/package, 50 lines/class, 5 lines/method, 2 args/method).
  8. No classes with more than two instance variables.
  9. No getters/setters/properties.
  10. All classes must have state (no static methods, no utility classes).
- **Two supporting heuristics**:
  - **Tell, Don't Ask** — tell objects to act, don't ask for data and process it elsewhere (≈ no getters/setters).
  - **Law of Demeter** — talk only to your friends, not strangers (≈ one dot per line).

## Key Concepts
- **Behavior attractors**: wrapping primitives gives related behavior a *home* (cures Primitive Obsession).
- **Orchestrators vs actuators**: classes with >1 instance variable tend to orchestrate; with 1 they actuate — separate responsibilities (rule 8).
- **Make invalid state unrepresentable**: let the compiler reject bad client code.
- **No getters for tests**: override equality instead of exposing fields just to assert.

## Code Examples
```
// First-class collection: behaviors (filters, joins) get a home
class InvoiceDetails { private List<InvoiceLine> lines; }
class Invoice { InvoiceDetails details; }
// Wrap primitives
class Invoice { void ApplyDiscount(Discount d); Money CalculateTotal(); }
```
- **Demonstrates**: rules 3 & 4 push behavior toward the data it belongs with (separation of concerns).

## Anti-patterns
- `dog.Body.Tail.Wag()` (coupling to far-away classes) → `dog.ExpressHappiness()`.
- Long names that hide a missing concept (don't abbreviate — make it explicit).
- Adding public getters/setters just to test.

## Key Takeaways
1. Calisthenics improves design by *constraint*; expect frustration, push through.
2. Wrapping primitives and collections gives behavior a home.
3. Tell-Don't-Ask and Law of Demeter are the principles underneath.

## Connects To
- **Ch8 (Code Smells)**: each broken rule maps to a smell (the first "why").
- **Ch12 (Cohesion/Coupling)**, **Ch14 (Connascence)** — deeper "whys."
