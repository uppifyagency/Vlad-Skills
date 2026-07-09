# Chapter 10: Testing Legacy Code

## Core Idea
"Legacy code is simply code without tests" (Feathers). To change it safely, first get it under test by breaking dependencies and characterizing actual behavior — minimizing changes to production code.

## Frameworks Introduced
- **Seams** (Feathers): soft points where you separate coupled parts to test in isolation. If deps are injected (constructor/setter), swap a Test Double; for static/local deps, introduce a seam.
- **Inheritance seam technique** (minimal prod-code change, automatable):
  1. Extract the coupled behavior into a `protected virtual` method.
  2. In test code, subclass and override that method to control it.
  3. Test via the subclass.
- **Characterization tests** (Feathers): describe what code *actually does* (not what it should).
  1. Put code in a test harness. 2. Write an assertion you know will fail. 3. Let the failure reveal actual behavior. 4. Change the test to expect it. 5. Repeat for all degrees of freedom. 6. Name by business behavior.
- **Golden Master**: capture input→output of a system, then detect any change.
  - Feasibility: clear inputs/outputs? same output for same input (isolate side effects)? can you capture output / inject input without changing behavior?
  - Generate: fake inputs persisted to file → test loads, injects, captures output → measure coverage, repeat to ~100%.
  - Assert: given Golden Master input, expect Golden Master output; commit files; mutate prod code to verify the test fails.
- **Approval Tests** (Falco): framework based on Golden Master; serializes output a human marks as approved. Also used for **locking code** for refactoring. **Combination Tests** exercise input combinations (beware combinatorial explosion).

## Key Concepts
- **Peel and Slice** (Falco): break deps when functions can be passed as parameters.
- **Locking tests**: temporary tests added around code to enable refactoring; removed once components are isolated and unit-tested.
- Expanded "stay in the green" toolbox: Approval, Characterization, Golden Master, Model-based, Property-based tests.

## Reference Tables — Which technique?
| Need | Technique |
|---|---|
| Deep understanding of legacy code | Characterization tests (slow, best insight) |
| Superficial understanding + clear I/O | Golden Master / Approval Tests |

## Anti-patterns
- Changing untested production code aggressively.
- Refactoring before any safety net exists.

## Key Takeaways
1. Get legacy code under test before changing it.
2. Seams (esp. inheritance seam) break dependencies with minimal prod-code change.
3. Characterization captures actual behavior; Golden Master/Approval lock it down.

## Connects To
- **Ch7 (stay in the green)**, **Ch9 (Test Doubles)**.
