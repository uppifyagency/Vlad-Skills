# Chapter 1: The Find-and-Fix Loop

## Core Idea
Model capabilities advanced unevenly: **finding vulnerabilities is now easy to parallelize, so the bottleneck moved to verification, triage, and patching.** Secure code by running a six-step loop, and budget for everything *after* the scan.

## Frameworks Introduced
- **The find-and-fix loop (6 steps)**: threat model → sandbox → discovery → verification → triage → patching.
  - When to use: any time you want to systematically secure a codebase with Claude.
  - How: do steps 1–2 once per codebase (setup), then run steps 3–6 repeatedly (the defender's loop).
- **Setup vs. loop split**:
  - **Setup (once, revisit on system change)**: 1) Threat model — decide what counts as a vuln before scanning. 2) Sandbox — isolate agents and prove exploits.
  - **Loop (repeated against source)**: 3) Discovery 4) Verification 5) Triage 6) Patching.
- **Recall-then-precision**: discovery maximizes recall (find everything, even unlikely); verification maximizes precision (cut the non-exploitable). Never merge them.

## Key Concepts
- **Defender's loop**: the repeating discover/verify/triage/patch cycle powered by one-time threat-model + sandbox investment.
- **Long tail**: a large codebase keeps trickling vulns even unchanged; models are stochastic, so no run hits zero.
- **First-run effect**: the first scan surfaces the most (and simplest) findings; later runs find fewer but more complex ones.

## Mental Models
- Think of threat-model + sandbox as **fixed capital**; discovery/verify/triage/patch as the **operating cycle** that runs on it.
- Treat scanning as cheap and the post-scan pipeline as the scarce resource. "Budget for the pipeline *after* the scan before you budget for more scanning."
- Decide when to stop a first iteration based on **net-new findings** vs. your **risk tolerance** for that system.

## Anti-patterns
- **Expecting zero findings on the nth run**: large codebases have a long tail; absence of new findings ≠ secure.
- **Over-investing in more scanning before triage capacity exists**: you'll drown in unverified findings.

## Key Takeaways
1. Run setup (threat model + sandbox) once; run the four-step loop repeatedly.
2. On a new codebase, run the loop multiple times; afterward scan periodically or on meaningful change.
3. The constraint is verification/triage/patching — staff and tool those, not just discovery.
4. Discovery = recall; verification = precision. Keep them separate (see ch04, ch05).
5. Anthropic's own open-source scanning disclosed 1,596 vulns by May 2026; only ~97 were patched — illustrating the post-discovery bottleneck.

## Getting Started (operational)
- Clone `defending-code-reference-harness` and run `/quickstart` in Claude Code for an interactive walkthrough on a demo target; `/customize` adapts it to your environment.
- On your own code: pick one service/package → bootstrap a threat model from code + docs → interview a system owner → build a sandbox → scan → verify with an independent agent → triage by your criteria → review everything rated high+ → patch → re-scan periodically.
- Event-driven maturity: bug-bounty report triggers automated variant analysis; a security review triggers scanning with candidate findings attached; a verified vuln updates static-analysis tooling to prevent recurrence.

## Connects To
- **Ch 2 (Threat model)** & **Ch 3 (Sandbox)**: the one-time setup.
- **Ch 4–7**: the repeating loop.
- **External**: Claude Security (managed product), `claude-code-security-review` GitHub Action.
