# Chapter 18: Behavior-Driven Development (Love Your Requirements)

## Core Idea
BDD (Dan North) structures the conversation about requirements so everyone shares a definition of "done," escaping "that's not what I asked for" and "I forgot to tell you." Tests-as-requirements are the **poka-yoke** (mistake-proofing) of software.

## Frameworks Introduced
- **Poka-yoke** (Shingo / Toyota): mistake-proofing — no defect should be passed downstream. **Mistakes** are inevitable human errors; **defects** are mistakes that reach the customer (= "bugs"). Test suites are our poka-yoke; feedback is the cure.
- **Three categories of bugs** (root-cause lens):
  1. Requirements correct, code wrong → fixed by test automation + good design.
  2. Requirements incorrect/incomplete, code correct → upstream miscommunication.
  3. Requirements correct but misunderstood by developer → BDD/examples eradicate these.
- **Story structure**: Title + Narrative (As a [role], I want [feature], So that [benefit]) + Acceptance Criteria as **Scenarios** (Given context / When event / Then outcome).
- **Three Amigos**: product owner/BA (what the business wants) + developer (how) + tester (how to prove it) have the conversation "just in time" → produce Acceptance Criteria.
- **Acceptance Tests done right** — properties: **Readable by business folks** (the "glue"); **Feature complete** (full contract, no partial coverage); **Fast** (slow tests get skipped → late feedback); right **Boundaries** (hit the application layer, skip infra/UI for speed).
- **Walking skeleton** (Cockburn): tiny end-to-end implementation linking the main architectural components; build it first to face infra/integration pain early.

## Key Concepts
- **User story = placeholder for a conversation** aiming at shared understanding (not a detailed spec to hand off).
- **Acceptance criteria are about examples** (Wittgenstein, Specification by Example/Adzic): examples use data, transcend language, become automatable proof of correctness, kill category-3 bugs.
- **Ubiquitous language**: shared business vocabulary established through the conversation.
- Acceptance criteria = never-stale documentation; every bug is traceable to its story → identify category 1/2/3 with surgical accuracy.

## Code Examples
```
// Readable acceptance test (EasyBdd-style, by Marco Consolaro)
public void Refunded_items_should_be_returned_to_stock() {
  Given(Customer_previously_bought_an_item);
  And(I_currently_have_four_items_in_stock);
  When(He_returns_the_item_for_a_return);
  Then(I_should_have_five_items_in_stock);
}
```
- **Demonstrates**: business-readable scenarios in code (underscores don't scare business people; complexity does).

## Anti-patterns
- Heavyweight BDD frameworks when a one-class micro-framework suffices.
- Slow acceptance suites (run overnight) — feedback arrives too late.

## Key Takeaways
1. BDD captures the conversation as Given-When-Then acceptance criteria.
2. Examples kill category-3 (misunderstanding) bugs.
3. Acceptance tests: business-readable, complete, fast; build a walking skeleton first.

## Connects To
- **Ch17 (double-loop / acceptance)**, **Ch4 (Given-When-Then = AAA)**, **Ch19 (knowledge crunching, three amigos).**
