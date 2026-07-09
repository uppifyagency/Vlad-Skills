# Cheatsheet — Using LLMs to Secure Source Code

## The loop at a glance
```
SETUP (once):   1 Threat model  →  2 Sandbox
LOOP (repeat):  3 Discovery  →  4 Verification  →  5 Triage  →  6 Patching
                (recall)        (precision)        (priority)   (root cause)
```
Bottleneck = verification/triage/patching, NOT discovery. Budget the pipeline after the scan first.

## Recall vs. precision
| Step | Optimize for | Rule |
|------|-------------|------|
| Discovery | Recall | Find everything, even unlikely; report unproven as *unproven* |
| Verification | Precision | Independent agent; assume false positive; disprove |
| **Never** | — | Let one agent do both → drops true positives |

## Discovery prompt = short
- Give **why** + **what** + **which system** + **output format** (with escape hatch).
- Leave **how** to the model. Long checklists → fewer novel bugs.
- Partition → parallel agents per partition → system-level pass. Don't just add agents.

## Verifier setup
- Fresh container, no shared FS/history.
- Inputs = (1) finding/PoC, (2) codebase only.
- Prompt: "assume false positive, find why it's wrong."
- Low precision? → multiple verifiers + majority vote + judge.
- Adversarial verifier ≈ halves FPs; + working PoC ≈ near-zero FPs.

## Sandbox checklist
- [ ] Container for code-reading agent; microVM/VM for running target + PoCs
- [ ] NO credentials reachable (`~/.aws`, `~/.ssh`, `.env`)
- [ ] Network ON only during setup → snapshot → network OFF → allow only model API via proxy
- [ ] Pin image tags, commit SHAs, deps, build commands; cache local
- [ ] Enforce constraints in code/config, not by telling the model
- No faithful sandbox? Start with discovery; flag findings *unproven*; build sandbox later.

## Severity rubric (answer in writing BEFORE scoring)
| Factor | Question |
|--------|----------|
| Reachability | Real entry point or internal-only? |
| Attacker control | Untrusted input reaches sink intact? |
| Preconditions | Non-default setting / flag / timing window? |
| Authentication | Unauth, user, or admin? |
| Read vs. write | Read-only or can modify? |
| Blast radius | One user/tenant or all/platform? |

**Threshold (tune it):**
- 0 preconditions + unauth remote → **Critical/High**
- 1–2 preconditions OR authenticated → **Medium**
- 3+ preconditions OR local-only → **Low**

## Dedup rules
**Duplicate**: same root cause reworded · same vuln at many call sites · missing global protection reported per-endpoint · cause + consequence in same path.
**Distinct**: different classes in same file · different vars → different sinks · two bugs in one helper · same missing check on two endpoints needing *separate fixes*.
Deterministic first pass: same file + same category + line numbers within ~10.

## Patch validation ladder (cheapest first)
1. **Build** — compiles, new tests pass
2. **Reproduce** — original PoC now FAILS (catches ineffective)
3. **Regressions** — original suite still passes (catches over-restrictive)
4. **Re-attack** — fresh discovery agent probes patch (catches incomplete)
→ then **minimal patch**: smallest root-cause fix, no refactor/cleanup. Human owns it.

## Patching musts
- Failing test first (TDD) → fix root cause (not call site) → test passes.
- Hunt variants: **same pattern** (other call sites) + **same class** (more of the bug type).
- Update `THREAT_MODEL.md` + next-scan context with validated findings.

## Threat model = used twice
- **Discovery** → as scope (partition, prioritize, skip out-of-scope).
- **Triage** → as filter (calibrate severity; "we trust authed clients" kills a class of criticals).
- Shostack's 4 Qs: build? · go wrong? · doing about it? · did we do well?

## Companion harness
`/quickstart` (demo walkthrough) · `/customize` · skills: `threat-model`, `vuln-scan`, `triage`, `patch` · `claude-code-security-review` GitHub Action.
