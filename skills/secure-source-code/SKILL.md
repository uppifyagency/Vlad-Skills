---
name: secure-source-code
description: "Knowledge base from \"Using LLMs to secure source code\" by Anthropic (Eugene Yan & Henna Dattani). Use when running the find-and-fix loop: threat modeling, sandboxing, vulnerability discovery, verification, triage, and patching a codebase with Claude."
allowed-tools:
  - Read
  - Grep
argument-hint: [step name, e.g. threat-model | discovery | verification | triage | patching]
---

# Using LLMs to Secure Source Code
**Author**: Anthropic — Eugene Yan & Henna Dattani | **Type**: methodology guide | **Steps**: 6 | **Generated**: 2026-06-05

## How to Use This Skill

- **Without arguments** — load the find-and-fix loop and the core operating rules below.
- **With a step** — ask about `threat-model`, `sandbox`, `discovery`, `verification`, `triage`, or `patching`; I read that chapter before answering.
- **Browse** — ask "what chapters do you have?" for the full index.

When you ask about something not in Core below, I read the relevant chapter file first.

---

## Core Operating Principle

> **Discovery is now easy to parallelize. The bottleneck has shifted to verification, triage, and patching.** Budget for the pipeline *after* the scan before you budget for more scanning.

A one-time investment in **threat modeling** + **sandboxing** powers a repeating **defender's loop**: discover → verify → triage → patch. The first run yields the most findings; later runs yield fewer but harder ones. Don't expect any run to hit zero — code has a long tail and models are stochastic. On a new codebase, run the loop several times; then scan periodically or whenever code changes meaningfully.

## The Find-and-Fix Loop (6 steps)

**Setup (once per codebase, revisit when the system changes):**
1. **Threat model** — decide what counts as a vulnerability *before* scanning. → `ch02`
2. **Sandbox** — isolate agents AND prove exploitability by detonating PoCs. → `ch03`

**The loop (run against the source, repeatedly):**
3. **Discovery** — find vulns. Optimize for **recall**. → `ch04`
4. **Verification** — confirm exploitability independently. Optimize for **precision**. → `ch05`
5. **Triage** — dedupe by root cause, score severity, prioritize. → `ch06`
6. **Patching** — fix root cause via TDD, hunt variants, validate, hand to a human. → `ch07`

## Highest-Leverage Rules When Applying the Loop

- **Ground every step in a `THREAT_MODEL.md`.** The #1 cause of false positives is the model misunderstanding your trust boundaries. Well-documented threat models made findings "exploitable 90% of the time." Name what is trusted (config files, authed clients). Give the *same* threat model to discovery AND triage.
- **"What have people exploited before" beats "find me vulnerabilities."** Mine past CVEs/security-fix commits into "bug-shape" hints; ask: *was the fix complete?* and *was it applied everywhere else?*
- **Keep discovery prompts SHORT.** Counterintuitively, prescriptive checklists *reduce* novel findings. Give the why/what, leave the how to the model. (→ `ch04`)
- **Never let one agent both discover and verify** — it self-censors and drops true positives. Verifier runs in a **fresh container**, sees only the finding + the codebase (not the finder's reasoning), and is prompted to **disprove** the finding. Adversarial verification ~halves false positives; requiring a working PoC brings them near zero. (→ `ch05`)
- **Prove exploitability with a PoC whenever you have a sandbox.** A finding is a true positive only if you can build and run a PoC on the test bed. Failure to build a PoC is *not* proof of a false positive, though.
- **Pin everything in the sandbox** (image tags, commit SHAs, deps, build commands) so finder, verifier, and the real attacker operate on identical artifacts. Never expose credentials (`~/.aws`, `~/.ssh`, `.env`). (→ `ch03`)
- **Score severity from evidence, not bug class.** Make the model answer reachability / attacker-control / preconditions / auth / read-vs-write / blast-radius *before* assigning severity, or it anchors ("SQL injection → critical"). (→ `ch06`)
- **Patch the root cause, not the call site.** Write a failing test first (TDD), fix, confirm the test passes and the PoC stops working, check regressions, then re-attack with a fresh agent. Keep the patch minimal — over-restrictive patches break dependent services. A human still owns the patch. (→ `ch07`)
- **Don't brute-force horizontal scaling.** More agents → mostly duplicates. Partition the attack surface first, fan out one agent per partition, then a system-level pass.
- **Avoid alert fatigue.** A pile of non-exploitable or severity-inflated findings makes engineers stop reading *all* of them. Send a short, ranked, owned list.

## No sandbox? You can still start.
Frontier models find vulns well from source alone. Skip to **discovery**, flag unreproduced findings as *unproven*, and budget more verification time. Invest in the sandbox later once finding volume justifies it.

---

## Chapter Index

| # | Step | Key Frameworks |
|---|------|----------------|
| [ch01](chapters/ch01-find-and-fix-loop.md) | The find-and-fix loop | 6-step loop, recall-vs-precision, setup-vs-loop, getting started |
| [ch02](chapters/ch02-threat-model.md) | Threat model | Bootstrap + interview, Shostack's 4 questions, bug-shape hints, THREAT_MODEL.md |
| [ch03](chapters/ch03-sandbox.md) | Sandbox | Isolation matching, snapshot+no-network, pinning, prove-exploitability |
| [ch04](chapters/ch04-discovery.md) | Discovery | Short prompts, partition→fan-out→system pass, build tools, recall |
| [ch05](chapters/ch05-verification.md) | Verification | Independent verifier, disprove prompt, majority vote, PoC |
| [ch06](chapters/ch06-triage.md) | Triage | Root-cause dedup, 6-factor severity rubric, threat-model filter |
| [ch07](chapters/ch07-patching.md) | Patching | TDD, root-cause + variants, validation ladder, minimal patch |

## Topic Index

- **Adversarial verification / disprove** → ch05
- **Alert fatigue** → ch06
- **Bug-shape hints / past CVEs** → ch02
- **Credentials / secrets isolation** → ch03
- **Deduplication (root cause)** → ch06
- **Discovery prompting** → ch04
- **Egress / network lockdown / proxy** → ch03
- **Firecracker / microVM / gVisor** → ch03
- **Getting started / quickstart** → ch01
- **Majority vote / judge agent** → ch05
- **Partitioning the attack surface** → ch04
- **Patch validation ladder** → ch07
- **PoC (proof of concept)** → ch03, ch05, ch07
- **Pinning dependencies** → ch03
- **Recall vs precision** → ch01, ch04, ch05
- **Root cause vs call site** → ch06, ch07
- **Sandbox fidelity to prod (WAF/auth/datastore)** → ch03
- **Severity scoring rubric** → ch06
- **Shostack's four questions** → ch02
- **THREAT_MODEL.md** → ch02
- **Trust boundaries** → ch02, ch06
- **TDD for patches** → ch07
- **Variant analysis (same pattern / same class)** → ch07

## Companion tooling (Anthropic reference harness)
`defending-code-reference-harness` ships runnable skills mirroring these steps: `threat-model`, `vuln-scan`, `triage`, `patch`. In Claude Code, `/quickstart` walks the loop on a demo target; `/customize` adapts the harness. Also: `claude-code-security-review` (PR-time GitHub Action), Claude Security (managed product).

## Supporting Files

- [glossary.md](glossary.md) — all key terms with definitions
- [patterns.md](patterns.md) — concrete techniques, prompts, and patterns per step
- [cheatsheet.md](cheatsheet.md) — quick reference: rules, severity table, validation ladder

---

## Scope & Limits

This skill captures the guide's methodology only. It is not a substitute for the runnable harness, a real sandbox, or human ownership of patches. Generated patches fail in predictable ways (symptom-not-root-cause, blocking legitimate input, breaking dependencies) — validate hard, then have a human review.
