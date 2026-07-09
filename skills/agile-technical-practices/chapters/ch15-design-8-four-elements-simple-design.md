# Chapter 15: Design VIII — The Four Elements of Simple Design

## Core Idea
The highest-level design goalset (Kent Beck / Rainsberger) — **goals with priority**, not rigid rules. Apply *in order*. Expressivity (clarity) is the most underrated element.

## Frameworks Introduced
- **The Four Elements (in priority order)**:
  1. **Passes its tests** — no point in beautiful code that doesn't work; tests enable safe refactoring + documentation.
  2. **Minimizes duplication** — duplication is the first smell; removing it often reveals new intent-revealing abstractions.
  3. **Maximizes clarity** — favor the reader; achieved by naming *and* meaningful abstractions. Aim for *obvious* code: "Do I really need to be this explicit?" = goal reached.
  4. **Has fewer elements** — the icing; fewest classes/methods once the first three hold.
- **Naming as a process** (Belshee): names evolve through nonsense → accurate-but-vague → precise → meaningful. Pick a name, keep moving it right; don't agonize up front. *Naming is design.*

## Key Concepts
- **Alternative definitions** (all express the same goals): "Passes tests / Reveals intention / No duplication / Fewest elements"; "Runs all tests / Maximizes cohesion / Minimizes coupling / Says everything once."
- The authors' **personal definitions**:
  - *Pedro*: Correct & provable behavior / Favors the reader / Balanced cohesion & coupling / Minimal elements.
  - *Marco*: Proves business correctness with tests / Expresses functional behavior / Minimizes entropy.
  - *Alessandro*: Correct & provable behavior / Obvious code / Behavior attractors / Minimal moving parts.
- Clarity is *reduced* by: code smells, SOLID violations, low cohesion, high coupling, high connascence.

## Mental Models
- These four are *trade-off guides* when refactoring design — apply them in order of priority.
- Expressivity is a fundamental property of good design; readable isn't enough — aim for *obvious*.

## Anti-patterns
- Optimizing "fewer elements" before clarity/duplication.
- Trying to find the perfect name in one shot.

## Key Takeaways
1. Apply the four elements *in order*: tests → duplication → clarity → fewer elements.
2. Naming is iterative design; keep refining toward "meaningful."
3. Make code obvious, not merely readable.

## Connects To
- **Ch3/Ch7 (tests, duplication)**, **Ch8–14 (clarity reducers)**, **Ch16 (entropy).**
