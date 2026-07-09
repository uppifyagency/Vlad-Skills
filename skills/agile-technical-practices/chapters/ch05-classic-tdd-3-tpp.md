# Chapter 5: Classic TDD III — Transformation Priority Premise

## Core Idea
The **Transformation Priority Premise (TPP)** removes the ambiguity in "obvious implementation" by ranking code transformations from simplest to most complex — always prefer the simpler one. "As tests get more specific, code gets more generic" (Uncle Bob).

## Frameworks Introduced
- **TPP table** (prefer transformations at the top):
  | # | Transformation | Example |
  |---|---|---|
  | 1 | {} → nil | return nil |
  | 2 | nil → constant | return "1" |
  | 3 | constant → constant+ | "1" → "1"+"2" |
  | 4 | constant → scalar | return argument |
  | 5 | statement → statements | min(max(0,arg),10) |
  | 6 | unconditional → conditional | if(cond) 1 else 0 |
  | 7 | scalar → array | dog → [dog,cat] |
  | 8 | array → container | |
  | 9 | statement → tail recursion | a+b → a+recursion |
  | 10 | if → loop | |
  | 11 | statement → recursion | |
  | 12 | expression → function | today-birth → CalcBirthDate() |
  | 13 | variable → mutation | (introduces mutation last) |
  - When to use: when a test is failing, evolve production code starting at transformation 1, stop when green. New test → stay on same transformation or move down one.
  - "Gear-changing" transformations: #6 (introduces selection), #9 (introduces iteration via recursion).

## Key Concepts
- **Mutation is last (#13)**: keep everything immutable as long as possible — this is why recursion (#9–11) is favored over loops (#10) earlier.
- **Adapt the table**: it's a starting point — shape it to your language/style once comfortable.
- Do the kata twice (once without TPP, once with) to witness the difference.

## Mental Models
- Use TPP as the *definition* of "obvious implementation" from Ch3 — process and rationale instead of pure instinct.
- When refactoring to remove duplication, first try a *simpler* transformation; move to a more complex one only if needed.

## Anti-patterns
- Jumping steps on the table → pause, look for a simpler transformation.
- Reaching for mutation/loops early when recursion would keep the code simpler.

## Key Takeaways
1. TPP makes "obvious implementation" concrete and ranked by simplicity.
2. Evolve code by moving *down* the table only when forced.
3. Favor immutability; mutation is the last resort.

## Connects To
- **Ch3** (the three methods of moving forward), **Ch15** (Four Elements: keep complexity/entropy low).
