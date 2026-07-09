# Chapter 3: Classic TDD I — Test-Driven Development

## Core Idea
Classic TDD (Kent Beck; a.k.a. Detroit/Chicago school) drives code through a **Red → Green → Refactor** cycle governed by three laws, taking the smallest possible steps.

## Frameworks Introduced
- **The Three Laws of TDD** (formalized by Uncle Bob):
  1. Write no more of a unit test than is sufficient to fail (compilation failures count as failures).
  2. Write no more production code than is sufficient to make the one failing test pass.
  3. Write no production code unless it is to make a failing test pass.
- **Three methods of moving from Red to Green**:
  - **Fake it** — return the exact constant the test expects. "Something that works beats something that doesn't."
  - **Obvious implementation** — when you're sure, just write it.
  - **Triangulation** — add a new, more specific test that forces the code to generalize (tests as pivot points).
- **Rule of Three** (refactor trigger): "Extract duplication only when you see it for the **third** time." Duplication is far easier to refactor than the wrong abstraction.
- **Degrees of freedom** (6DoF metaphor): stay on one behavior until it's fully done (happy + sad paths, averages + extremes) before moving to the next. Don't jump between behaviors.

## Key Concepts
- **Fail for the right reason**: an unexpected fail (exception, missing import) is *not* a valid fail. Missing implementation is.
- **Tests as**: a safety net, living documentation, and design feedback (hard-to-write tests = improvable design).
- **Behavior-oriented test names**: name tests for business behavior, not technical details or class/method names.

## Code Examples
```
class CarShould {
  [Test] void decrease_speed_when_brakes_are_applied() {}
  [Test] void increase_speed_when_accelerator_is_applied() {}
}
```
- **Demonstrates**: read the test name as a sentence — "Car should decrease speed when brakes are applied." Rename-safe (no class/method names leaked).

## Reference Tables — FizzBuzz walkthrough (strategy progression)
| Input | Output | Strategy |
|---|---|---|
| 1 | "1" | fake it |
| 2 | "2" | obvious implementation |
| 4 | "4" | refactor (remove duplicated ifs) → `return str(number)` |
| 3 | "fizz" | triangulation + obvious implementation |

## Anti-patterns
- Technical test names (`myMethodReturnsSomething`), leaking implementation (`CommandPatternTest`).
- Removing duplication too soon → wrong abstraction.
- Writing smart/clever code before the refactor phase.

## Key Takeaways
1. One failing test at a time; smallest step to green; then refactor.
2. Fake it → Obvious → Triangulate as you gain certainty.
3. Apply the Rule of Three before extracting abstractions.
4. Stay in one behavior (degree of freedom) until complete.

## Connects To
- **Ch4** (assertion-first, AAA), **Ch5** (TPP defines "obvious implementation").
