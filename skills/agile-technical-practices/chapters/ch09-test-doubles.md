# Chapter 9: Test Doubles

## Core Idea
Test Doubles (Meszaros) are objects used in place of real ones for testing. Their *primary* value is **design feedback** (guiding object composition by focusing on behavior/interactions), not just isolating third-party libraries. Driven by **Command-Query Separation**.

## Frameworks Introduced
- **Command-Query Separation (CQS)** (Meyer): an interface has two method types.
  - **Query** — returns state, changes nothing (idempotent).
  - **Command** — changes state (side effect), returns void.
- **Usage pattern**: **Stubs for Queries (in Arrange)**, **Mocks for Commands (in Assert)**.
  - Stubs "make happy noises" — return canned data for queries.
  - Mocks verify a behavior/side-effect occurred.
- **The 5 types of Test Doubles**:
  - **Dummy** — fills a parameter list, never used (often signals design smell).
  - **Stub** — pre-programmed responses to queries.
  - **Fake** — handmade stub ("poor man's stub").
  - **Mock** — set up with expectations; verifies commands.
  - **Spy** — handmade mock ("poor man's mock").

## Key Concepts
- **Only mock types you own**: wrap external libraries in thin abstractions (behavior-first) and double the wrapper. Restores design primacy.
- **Verify as little as possible**: over-specified tests become **fragile** (fail on unrelated changes). "A specification should be as precise as possible, but not more precise."
- **Don't double isolated objects**: objects with no collaborators only need state assertions.
- **Don't add behavior to doubles**: logic in a mock tests the test infrastructure (a Shotgun Surgery trap).
- **Only double immediate neighbors**: nested mock setups signal Feature Envy / Inappropriate Intimacy / Message Chains / Law of Demeter violations.
- **CQS trade-offs**: weak violation = returning a result for a command (sometimes OK, e.g. HTTP status); strong violation = a query changing state (avoid — violates Least Astonishment).

## Code Examples
```
public class Copier {
  public Copier(ISource source, IDestination destination) {...}
  public void Copy() {}    // reads source, writes destination until '\n'
}
```
- **Demonstrates**: Character Copier kata — practice Spies (hand-written) and framework Mocks.

## Anti-patterns
- Many doubles passed to one SUT → Long Parameter List / Large Class / Long Method.
- Objects that are both Stub and Mock (split responsibilities).

## Key Takeaways
1. Stubs for queries (arrange), Mocks for commands (assert).
2. Only double types you own and immediate neighbors.
3. Over-mocking = fragile tests and leaked design problems.

## Connects To
- **Ch17 (Outside-In/London school)** uses mocks to sketch design.
- **Ch8 (smells)**, **Ch13 (Least Astonishment)**.
