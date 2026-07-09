# Patterns & Techniques — Using LLMs to Secure Source Code

## Bootstrap-then-interview threat modeling
**When to use**: starting on any codebase; before the first scan.
**How**: feed the model day-one onboarding material (architecture docs, wikis, entry points, git history, past vulns) → have it produce system context, assets, entry points, trust boundaries → cluster past bugs into vuln classes → then interview a system owner using Shostack's four questions to refine the draft.
**Trade-offs**: interview is optional but adds context code can't supply; skipping it lowers fidelity.

## Bug-shape mining (the "cheat-code")
**When to use**: the codebase has CVE history or security-fix commits.
**How**: review past fixes, distill "bug-shape" hints, ask the model — *was the fix complete?* and *was it applied everywhere else?*
**Trade-offs**: high-yield (three exploitable issues in an hour for one team) but limited to known bug shapes; pair with open-ended discovery.

## Setup-snapshot-restore sandbox
**When to use**: any autonomous scanning; whenever you need reproducible runs.
**How**: network on only during setup (pull deps, build, install tools, deploy, run tests) → snapshot → cut network, allow only model API via local proxy → load snapshot per run.
**Trade-offs**: upfront effort; if a faithful sandbox is impractical, start with discovery and verify without PoCs.

## Pin-to-production artifacts
**When to use**: building any sandbox where finder/verifier/attacker must match reality.
**How**: pin image tags, commit SHAs, dependencies, build commands; cache locally for no-network builds.
**Trade-offs**: maintenance as production drifts; prevents false findings from version mismatch.

## Short-prompt discovery
**When to use**: the discovery step.
**How**: give goal + context (why/what/which system) and a structured output format with an escape hatch; leave the *how* to the model. Optionally name a vuln class to focus.
**Trade-offs**: less control over method; but prescriptive checklists demonstrably reduce novel findings.

## Partition → fan-out → system pass
**When to use**: large codebases; to avoid duplicate shallow bugs.
**How**: first pass partitions by attack surface/endpoint/component → parallel agents per partition → final system-level pass using partition findings as context.
**Trade-offs**: more orchestration than naive scaling, but brute-force horizontal scaling yields mostly duplicates.

## Live-system probing
**When to use**: a running target is available.
**How**: give the agent tools to send requests, inspect responses, query traffic logs so it tests reachability instead of guessing.
**Trade-offs**: needs a deployed target; pushed one team's true-positive rate to ~100%.

## Independent adversarial verification
**When to use**: after discovery, always.
**How**: fresh container, no shared filesystem/history; give only the finding/PoC + codebase; prompt to assume false positive and disprove; supply explicit true-positive criteria.
**Trade-offs**: extra compute; roughly halves non-exploitable findings.

## Multi-verifier majority vote (+ judge)
**When to use**: single-pass verification still leaks false positives.
**How**: run several independent verifiers (different angles or models) → majority vote → optional judge to decide between discovery and verification.
**Trade-offs**: more cost; higher precision.

## PoC-as-proof
**When to use**: sandbox reproduces production well enough.
**How**: have the verifier build and run a reproducible PoC; working PoC ⇒ exploitable.
**Trade-offs**: PoC failure is NOT proof of a false positive.

## Two-stage root-cause deduplication
**When to use**: triage, especially after high-recall scans.
**How**: cheap deterministic pass (same file, same category, line numbers within ~10) → qualitative model rules (duplicate vs. distinct) → optionally, patch-based dedup (does one patch disarm others' PoCs?).
**Trade-offs**: qualitative rules need care on "same missing check, different fixes" = distinct.

## Evidence-first severity scoring
**When to use**: assigning severity in triage.
**How**: model writes answers to the 6 factors (reachability, attacker control, preconditions, authentication, read vs. write, blast radius) *before* assigning severity; apply the precondition/auth/locality threshold ladder; feed the threat model.
**Trade-offs**: slower per finding; prevents bug-class anchoring and severity inflation.

## Test-driven patching
**When to use**: every patch.
**How**: write a failing test → fix the root cause → confirm test passes and suite is green.
**Trade-offs**: more upfront work; prevents silent regressions and proves the bug was real.

## Variant hunt (same pattern / same class)
**When to use**: immediately after a fix.
**How**: search for other call sites / copies of the buggy code (same pattern) and other instances of the bug class (same class).
**Trade-offs**: expands scope, but one vuln usually implies more.

## Patch validation ladder
**When to use**: before shipping any patch.
**How**: build → try to reproduce (PoC should fail) → check regressions (suite passes) → re-attack (fresh discovery agent probes the patch).
**Trade-offs**: each rung adds cost; catches ineffective, broken/over-restrictive, and incomplete patches respectively.

## Minimal-patch simplification
**When to use**: after a patch validates.
**How**: prompt for the smallest change that fixes the root cause — no refactors, cleanups, or reformatting.
**Trade-offs**: less "tidying," but far easier human review and fewer new bugs.

## Backlog clearing
**When to use**: building trust with downstream engineers.
**How**: point the model at existing open findings (old scanners, prior models, bug-bounty intake) and triage/clear stale items.
**Trade-offs**: not new discovery, but high trust ROI.
