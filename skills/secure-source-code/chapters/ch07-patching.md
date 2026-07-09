# Chapter 7: Patching — Close the Loop and Improve Context for the Next Cycle

## Core Idea
Patching fixes the vulnerability *and* hardens the loop: update the threat model with verified findings and feed past findings into the next scan. Fix the **root cause** (not the call site), prove it with tests, hunt variants, validate hard, and keep the patch minimal — but a human still owns it.

## Frameworks Introduced
- **Test-driven patching.** Before patching, write a **new test that fails** with the existing code. Implement the fix. Confirm the same test now passes without breaking anything else. Without a test, the fix can silently regress and you can't retroactively prove the bug was real.
- **Root cause + two-level variant hunt.** Prompt the model to fix the **root cause**, not just one call site. Then look for variants:
  1. **Same pattern** — other call sites or copies of the buggy code elsewhere.
  2. **Same class** — a codebase with one SQL injection tends to have more.
- **Validation ladder (cheapest first):**
  1. **Build** — patch compiles and new tests pass.
  2. **Try to reproduce** — the original PoC should now fail (catches *ineffective* patches).
  3. **Check for regressions** — the original test suite still passes (catches *broken/over-restrictive* patches).
  4. **Re-attack** — a fresh discovery agent probes the patch as an attacker (catches *incomplete* patches).
- **Minimal patch rule.** After validating, simplify: prompt for the smallest change that fixes the root cause — no refactoring, no drive-by cleanups, no reformatting. Minimal patches are easier to review and less likely to add bugs.

## Key Concepts
- **Close the loop**: update `THREAT_MODEL.md` with validated findings + patches; feed findings into the next scan's context. Each cycle hardens the codebase and informs the next scan.
- **Human ownership**: the model writes the patch; a human owns it, focusing on nuances the model misses (incoming changes, code style).

## Mental Models
- Give the model feedback to iterate against: re-running the PoC against patched code turned inconsistent patches into reliably good ones. "The PoC is the validation."
- Patch quality failures are predictable — symptom-not-root-cause, blocking legitimate input, removing access to a dependent service — so validate against the ladder to make human review cheap.

## Anti-patterns
- **Patching the call site, not the root cause** → the vuln survives elsewhere.
- **Over-restrictive patches** (the most common failure): "as restrictive as possible, to the point that they would break connections with other services… break the dependencies that allow the service to work in the first place."
- **Skipping the failing-test step** → silent regressions, no proof the bug was real.
- **Shipping without an adversarial re-attack** → incomplete patches slip through.

## Key Takeaways
1. Write a failing test first, then fix, then confirm it passes (TDD).
2. Fix the root cause and hunt variants at both the same-pattern and same-class levels.
3. Run the validation ladder: build → reproduce → regressions → re-attack.
4. Simplify to the minimal patch that fixes the root cause.
5. Update the threat model and next-scan context with validated findings; a human owns the final patch.

## Connects To
- **Ch 2 (Threat model)**: patches update it, closing the loop.
- **Ch 3 (Sandbox)** & **Ch 5 (Verification)**: PoCs are re-run against patched code.
- **Ch 6 (Triage)**: patch-based dedup; triage output sets patch order.
- **External**: `patch` skill — generates a candidate diff per finding with an independent reviewer agent checking each one.
