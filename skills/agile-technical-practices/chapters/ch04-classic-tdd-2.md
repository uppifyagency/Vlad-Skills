# Chapter 4: Classic TDD II — Assertion-First & Unit Test Principles

## Core Idea
Write the **assertion first and work backward**, organize tests in **Arrange-Act-Assert** blocks, and keep unit tests **FIRST** (fast, isolated, repeatable, self-validating, timely).

## Frameworks Introduced
- **Write the assertion first, work backward**: don't name the test too soon. Order of writing:
  1. Write the assertion (`assert fizzBuzzed == "1"`).
  2. Write the Act line that produces the value.
  3. Write the Arrange block (if needed).
  4. *Finally*, name the test.
  - Why: test code exists *solely* to support the assertion — minimizes incidental test code.
- **Arrange-Act-Assert (a.k.a. Given-When-Then)**:
  - Arrange/Given — create preconditions.
  - Act/When — execute the subject under test.
  - Assert/Then — verify expected results.
  - Use blank lines, not comments, to separate blocks. Ideal unit test = 3 statements: create, call, assert.
- **FIRST unit-test principles**:
  - **Fast** — milliseconds, so you run them often.
  - **Isolated** — no dependency between tests; runnable in random order.
  - **Repeatable** — no assumed initial state, nothing left behind, no external services.
  - **Self-validating** — red or green, no manual interpretation.
  - **Timely** — written at the right time.

## Key Concepts
- **Test smells made obvious by AAA**: assertions intermixed with Act code; tests testing too many things.
- "Foo is a fine name" for a placeholder while you focus on the assertion — Pedro's habit.

## Code Examples
```
// Arrange (Given)
var fizzBuzzer = new FizzBuzzer()
// Act (When)
var fizzBuzzed = fizzBuzzer.FizzBuzz(1)
// Assert (Then)
assert fizzBuzzed == "1"
```
- **Demonstrates**: minimal three-statement test; comments shown only for teaching — drop them, use blank lines.

## Anti-patterns
- Naming the test before knowing the assertion (common beginner blocker).
- Tests depending on databases/file system or on each other.
- Manual test interpretation.

## Key Takeaways
1. Assertion first → Act → Arrange → name last.
2. AAA/GWT structure keeps tests readable and surfaces smells.
3. Unit tests must be FIRST.

## Connects To
- **Ch3** (builds on the three laws), **Ch17/Ch18** (Given-When-Then scales up to acceptance tests).
