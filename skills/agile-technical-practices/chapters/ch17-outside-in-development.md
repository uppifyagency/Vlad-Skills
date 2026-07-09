# Chapter 17: Outside-In Development (Flying)

## Core Idea
Outside-In is a **development mindset** (not just a testing style) that starts from the **public interface** — putting you in the user's shoes first. It bridges code to business naturally. Derived from Outside-In TDD ("London school" / mockist).

## Frameworks Introduced
- **Outside-In benefits** (vs classic, achievable in classic but with more effort): fits business-first view; naturally addresses YAGNI (nothing built unless required); minimizes entropy (focus on the simplest public interface); encourages expressivity/clarity.
- **Classic TDD (Chicago/Detroit) vs Outside-In TDD (London)**:
  - Classic: create a "mess," refactor to clean it; design decisions in the **refactor** phase; state-based assertions; explore when domain knowledge is low.
  - Outside-In: use **mocks to sketch** collaborators as soon as you write a test; design decisions in the **red** phase; collaboration-based assertions ("Tell, Don't Ask"); needs deeper design skill, more efficient and business-focused.
- **Double-Loop TDD**: outer loop = a failing **acceptance test** (executable definition of "done") → inner loop = the unit-test Red-Green-Refactor until the acceptance passes. May revisit outer design decisions; most decisions stay in the inner loop.
- **Test boundaries**: End-to-end (full flow + external systems, slow) → Acceptance (business requirements, all parts of *our* system) → Integration (technical, external connections) → Unit (atomic behaviors, very fast).
- **The Outside-In mindset**: outside→inside; high-level responsibilities→low-level details; main goal→steps; strategic→tactical; following the dependency flow.

## Key Concepts
- **Direction of dependencies**: from what's *more* likely to change toward what's *less* likely to change. The **domain** is the pure core with ideally no dependencies. Business logic shouldn't care about DB/web/CSV.
- **IDE leverage**: sketch interface/class/method, use "create type/method/interface" suggestions — development becomes mostly naming + autocomplete.
- **When which?** Low domain knowledge or beginner → classic TDD (feedback from the mess). Deep design knowledge + business focus → Outside-In. "Context is king" — use both.

## Code Examples
```
// London-school: mock the collaborator, assert the collaboration
var shoppingCart = new Mock<ShoppingCart>();
var controller = new ShoppingCartController(shoppingCart);
controller.Post(ACustomerId, ABookId, AQuantity);
shoppingCart.Verify.Add(ACustomerId, ABookId, AQuantity).WasCalled();
```

## Anti-patterns
- Mocking every abstraction layer — test the module as a black box through its public interface.
- Starting inside-out and implementing features you only *think* you'll need (YAGNI risk).

## Key Takeaways
1. Start from the public interface, in the user's shoes.
2. Double-loop: acceptance (outer) drives unit tests (inner).
3. Dependencies flow toward the stable domain core.

## Connects To
- **Ch9 (Test Doubles — heavily used)**, **Ch18 (BDD/acceptance)**, **Ch13 (DIP).**
