# Chapter 5: Verification — Filter Out Non-Exploitable Findings

## Core Idea
Verification optimizes for **precision**: independently confirm which findings are actually exploitable and exclude the rest. Adding an adversarial verifier roughly **halved** non-exploitable findings; requiring a working PoC brought the false-positive rate **near zero**.

## Frameworks Introduced
- **Independent verifier.** The verifier must be separate from the discovery agent:
  - Run in a **fresh container**, no shared filesystem or conversation history.
  - Give it only **(1)** the PoC or written finding and **(2)** the codebase — so it can hunt for mitigations the finder missed (upstream validation, auth gates, type constraints, unreachable code).
  - If exposed to the discovery agent's reasoning, it tends to just *agree* instead of testing the claim.
- **Disprove prompt (adversarial).** Prompt the verifier to assume each finding is a **false positive** and search for reasons it's wrong. Include clear true-positive criteria. This matters most when discovery output has no PoC.
- **Multiple verifiers + majority vote (+ judge).** If one pass lets too many through, run several independent verifiers — different angles or different models — and take the **majority vote**. Optionally add a separate **judge** to decide between discovery and verification results.
- **Build-and-run the PoC.** If your sandbox reproduces production well enough, have the verifier build and execute a reproducible PoC. If it works → exploitable. **Caveat: failure to produce a working PoC is NOT proof of a false positive.**

## Key Concepts
- **Precision vs. recall split**: doing both discovery and verification in one step makes the agent self-censor and drop true positives. "We learned this the hard way."
- **Compensating controls**: mitigations (WAF, auth, sanitization, unreachable code) the finder may have missed; the verifier's job is to find them.

## Mental Models
- Treat the verifier as a hostile skeptic whose goal is to *kill* the finding; only survivors are real.
- The two highest-leverage moves: (1) adversarial verifier, (2) require a PoC. Together they slash downstream triage and patching load.

## Anti-patterns
- **Coupling discovery and verification** in one agent/conversation → loses true positives.
- **Exposing the verifier to the finder's reasoning** → sycophantic agreement, not testing.
- **Treating "no PoC" as "false positive"** → wrongly discards real bugs.

## Key Takeaways
1. Verify in a fresh, isolated agent that sees only the finding + codebase.
2. Prompt it to disprove the finding and give it explicit true-positive criteria.
3. Use multiple independent verifiers + majority vote (and a judge) when precision is still low.
4. Build and run a PoC when the sandbox allows; a working PoC proves exploitability.
5. Never infer a false positive from PoC failure alone.

## Connects To
- **Ch 4 (Discovery)**: provides the findings/PoCs being verified.
- **Ch 3 (Sandbox)**: where the verifier reproduces and detonates PoCs.
- **Ch 6 (Triage)**: confirmed findings flow into dedup + severity scoring.
- **External**: `triage` skill does multi-vote verification per finding. One team: "Validation is the biggest holdup and the PoC is the validation" — scan the package, generate a PoC, deploy a mock app that uses it and triggers the PoC.
