# Glossary

**Acceptance Criteria** — what must be satisfied for a story to be accepted; expressed as Given-When-Then scenarios using examples (Ch18).
**Acceptance Test** — formalized acceptance criteria; business-focused, pass/fail, exercises all parts of *our* system (Ch17, Ch18).
**Approval Tests** — Falco framework based on Golden Master; serializes output a human approves; also locks code for refactoring (Ch10).
**Arrange-Act-Assert (AAA)** — unit-test structure: preconditions, execute subject, verify. = Given-When-Then (Ch4).
**Balanced Abstraction Principle (BAP)** — all constructs under a higher construct should be at the same abstraction level (Ch13).
**Behavior Attractor** — a type that pulls related behavior to one home (wrapping primitives) (Ch6).
**Bounded Context** — a subsystem mapping value-stream activity; virtues: isolation, comprehensibility, parallelization (Ch19).
**Bounded Rationality** — rationality limited by information, cognition, time (Simon); reason to keep things small (Ch19, Ch20).
**Characterization Test** — test describing what legacy code *actually* does (Feathers) (Ch10).
**Classic TDD (Chicago/Detroit)** — Beck's TDD: create a "mess," refactor; design in the refactor phase (Ch3, Ch17).
**Cohesion** — how strongly a module's responsibilities belong together; coupling within an element (Ch12).
**Combination Tests** — Approval Tests feature exercising input combinations (beware explosion) (Ch10).
**Command** — method that changes state, returns void (Ch9).
**Command-Query Separation (CQS)** — interfaces have Commands (mutate, void) and Queries (return, no mutation) (Ch9).
**Connascence** — two elements "born together": changing one forces changing the other; generalizes cohesion + coupling (Ch14).
**Connascence dimensions** — Degree, Locality, Strength (Ch14).
**Connascence types** — Name, Type, Meaning, Position, Algorithm (static); Execution Order, Timing, Value, Identity, Manual Task (dynamic) (Ch14).
**Coupling** — interdependence between components; types from Message (best) to Content (worst) (Ch12).
**Degrees of Freedom** — stay on one behavior until fully done before moving on (6DoF metaphor) (Ch3).
**Design Smell** — high-level warning: Rigidity, Fragility, Immobility, Viscosity, Needless Complexity/Repetition, Opacity (Ch8).
**Domain Event** — notification that systemically-relevant value was added; minimal info (type + IDs) (Ch19).
**Domain-Driven Design (DDD)** — the first "D" is the Business Domain; the domain model is the heart (Ch19).
**Double-Loop TDD** — outer acceptance loop drives inner unit-test loop (Ch17).
**DRY** — Don't Repeat Yourself (Ch3).
**Entropy (System)** — degree of disorder / number of possible states; minimize it (Shannon) (Ch16).
**EventStorming** — Brandolini; domain events drive collective discovery of the system (Ch19, Ch20).
**Fake** — handmade Stub ("poor man's stub") (Ch9).
**Feature Envy** — a class excessively using another's data; behavior should live with its state (Ch8).
**First-Class Collection** — wrap a collection in a class so its behaviors get a home (Ch6).
**FIRST** — unit tests: Fast, Isolated, Repeatable, Self-validating, Timely (Ch4).
**Five Whys** — iterative root-cause questioning (Toyota) (Ch19).
**Four Elements of Simple Design** — Passes tests, Minimizes duplication, Maximizes clarity, Fewer elements (Ch15).
**Golden Master** — capture system I/O to detect any behavior change (Ch10).
**Impact Mapping** — Goal → Actors → Impacts → Deliverables (Adzic) (Ch19).
**Inflection Point** — max worthwhile investment in flexibility; balances YAGNI vs plugin-ability (Ch13).
**Knowledge Crunching** — distilling domain info with experts into a useful model (DDD) (Ch19).
**Law of Demeter** — talk only to friends (self, attributes, params, created objects) (Ch6, Ch8, Ch12).
**Locking (code)** — temporary tests added to enable refactoring (Ch10).
**Mock** — double set with expectations; verifies commands (Ch9).
**Object Calisthenics** — 10 design-constraining rules (Ch6).
**Outside-In (London/Mockist) TDD** — start from public interface; mocks sketch design in the red phase (Ch17).
**Parallel Change** — Expand → Migrate → Contract; safe breaking changes (Kerievsky) (Ch7).
**Poka-yoke** — mistake-proofing (Shingo); test suites are software's poka-yoke (Ch18).
**PopcornFlow** — Perrone; continuous change via the 7-step POPCORN cycle (Ch20).
**Primitive Obsession** — using primitives instead of types; cure by wrapping (Ch6, Ch8).
**Principle of Least Astonishment** — design matches the reader's mental model (Ch13).
**Refused Bequest** — subclass throwing NotImplemented; wrong hierarchy / LSP violation (Ch8, Ch13).
**Rule of Three** — extract duplication only on the 3rd occurrence (Ch3).
**Seam** — soft point to break a dependency for testing (Feathers) (Ch10).
**Shotgun Surgery** — one change forces many small changes in many classes (Ch8).
**SOLID** — SRP, OCP, LSP, ISP, DIP (Ch13).
**Spy** — handmade Mock ("poor man's mock") (Ch9).
**Strong-Style Pairing** — ideas go from your head through someone else's hands (Falco) (Ch2).
**Stub** — pre-programmed responses for queries (Ch9).
**Tell, Don't Ask** — tell objects to act; don't pull data out to act elsewhere (Ch6).
**Test Double** — any object used in place of a real one for testing (Meszaros) (Ch9).
**Theory of Constraints (TOC)** — Identify → Exploit → Subordinate → Elevate → Repeat (Goldratt) (Ch19).
**Three Amigos** — PO/BA + developer + tester define acceptance criteria together (Ch18).
**Transformation Priority Premise (TPP)** — ranked code transformations, simplest first (Ch5).
**Triangulation** — add a specific test that forces code to generalize (Ch3).
**Ubiquitous Language** — shared business vocabulary (Ch18, Ch19).
**User Story** — placeholder for a conversation aiming at shared understanding (Ch18).
**User Story Mapping** — visualize the user journey as a backbone of activities (Patton) (Ch19).
**Value Stream** — end-to-end sequence of value-adding activities (Lean) (Ch19).
**Walking Skeleton** — tiny end-to-end implementation linking main architectural components (Cockburn) (Ch18).
**YAGNI** — You Aren't Going to Need It (Ch13, Ch17).
