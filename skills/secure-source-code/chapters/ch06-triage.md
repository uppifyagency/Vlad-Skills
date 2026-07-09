# Chapter 6: Triage — Deduplicate by Root Cause, Rank by Preconditions and Impact

## Core Idea
Verification confirms a finding is *exploitable*; triage decides *patching priority*. With models finding a hundred candidates before lunch, triage is now the bottleneck — and bad triage causes **alert fatigue** that makes engineers ignore even critical findings.

## Frameworks Introduced
- **Two-stage deduplication by root cause:**
  1. **Cheap deterministic pass**: same file, same category, vulnerability line numbers within ~10 lines of each other.
  2. **Qualitative model rules** on what remains:
     - **Treat as duplicate**: same root cause worded differently; same vuln at multiple call sites; a missing global protection (e.g. auth check) reported per-endpoint; a cause and its consequence flagged in the same path.
     - **Treat as distinct**: different vuln classes in the same file; different variables reaching different sinks; two independent bugs in one helper; the same missing check on two endpoints where *each needs its own fix*.
  - **Patch-based dedup** (if your harness generates patches): check whether one finding's patch also disarms others' PoCs.
- **6-factor severity rubric** — have the model **write out its answer to each before assigning severity** (prevents anchoring on bug class):
  - **Reachability** — reachable from a real entry point, or only internal?
  - **Attacker control** — does untrusted input reach the sink intact, or is it sanitized/constrained upstream?
  - **Preconditions** — non-default setting? specific feature flag? narrow timing window?
  - **Authentication** — unauthenticated, or requires a logged-in user / admin?
  - **Read vs. write** — read-only, or can the attacker modify data?
  - **Blast radius** — one user or all? one tenant or the platform? userland or kernel?
- **Scoring thresholds (starting point, tune to your system):**
  - 0 preconditions + unauthenticated remote → **critical/high**
  - 1–2 preconditions, or an authenticated path → **medium**
  - 3+ preconditions, or local-only → **low**

## Key Concepts
- **Alert fatigue**: too many duplicate or severity-inflated findings → engineers lose trust and stop reading reports. OSS maintainers are especially vulnerable.
- **Severity inflation**: models inflate severity from insufficient context (unknown attacker-controlled inputs, invisible compensating controls). Example: SQL injection is critical if unauthenticated, a non-issue if triggered only by an admin-only config file.

## Mental Models
- "Write the evidence first, then score." Going through the rubric before naming a severity stops "SQL injection, so critical" anchoring.
- Prioritize critical/high to avoid overwhelming downstream engineers; output a short, ranked, *owned* list, not a raw dump.
- A win that builds trust: point the model at the existing backlog (old scanner findings, prior models, bug-bounty intake) and clear stale items.

## Anti-patterns
- **Submitting a pile where most are non-exploitable or inflated** → loss of trust, ignored reports.
- **Scoring by bug class** instead of evidence.
- **Triaging without the threat model** → over/under-confident severity. Give the triage agent the **same threat model** the discovery agent gets; "we trust authenticated clients" can remove a whole class of criticals.

## Key Takeaways
1. Dedup by root cause: cheap deterministic pass first, then qualitative model rules.
2. Score severity from the 6-factor rubric, answering each factor in writing before assigning.
3. Use the threshold ladder (preconditions + auth + locality) as a starting point and tune it.
4. Feed the triage agent the threat model to calibrate severity to your environment.
5. Deliver a short, ranked, owned list — protect downstream engineers from alert fatigue.

## Connects To
- **Ch 2 (Threat model)**: the severity-calibration filter.
- **Ch 5 (Verification)**: supplies confirmed findings.
- **Ch 7 (Patching)**: triage output drives patch priority; patch-based dedup links back here.
- **External**: `triage` skill — multi-vote verification, cross-run dedup, re-ranking by derived exploitability.
