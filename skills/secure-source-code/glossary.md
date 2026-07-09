# Glossary — Using LLMs to Secure Source Code

**Adversarial verifier** — a verification agent prompted to assume a finding is a false positive and disprove it; roughly halves non-exploitable findings (Ch 5).

**Alert fatigue** — when too many duplicate or severity-inflated findings make engineers stop reading reports, even critical ones (Ch 6).

**Attacker control** — severity factor: does untrusted input reach the sink intact, or is it sanitized/constrained upstream? (Ch 6).

**Blast radius** — severity factor: who is affected if the PoC fires — one user vs. all, one tenant vs. platform, userland vs. kernel (Ch 6).

**Bootstrap (threat model)** — deriving a draft threat model from code, docs, git history, and past CVEs before any interview (Ch 2).

**Bug-shape hints** — patterns distilled from past CVE/security-fix commits; ask "was the fix complete?" and "was it applied everywhere else?" (Ch 2).

**Compensating control** — an existing mitigation (WAF, auth gate, sanitization, unreachable code) that prevents exploitation; the verifier hunts for these (Ch 5).

**Defender's loop** — the repeating discover → verify → triage → patch cycle built on one-time threat-model + sandbox setup (Ch 1).

**Discovery** — the step that finds vulnerabilities; optimizes for recall (Ch 4).

**Egress lockdown** — restricting outbound network so a sandboxed agent/target can't reach production; during scans, allow only the model API via a local proxy (Ch 3).

**Escape hatch** — a structured-report field letting the discovery model exit early on weak findings (Ch 4).

**Find-and-fix loop** — the six-step methodology: threat model, sandbox, discovery, verification, triage, patching (Ch 1).

**Firecracker** — microVM technology suggested for running targets and PoCs with strong isolation (Ch 3).

**gVisor** — container isolation used in the reference harness for agents and targets (Ch 3).

**Judge agent** — a separate agent that decides between discovery and verification results (Ch 5).

**Majority vote** — running multiple independent verifiers and taking the consensus to raise precision (Ch 5).

**Minimal patch** — the smallest change that fixes the root cause; no refactoring or cleanups, easier to review (Ch 7).

**Partitioning** — splitting the search space (by attack surface, endpoint, component) so parallel agents don't converge on the same shallow bugs (Ch 4).

**Precision** — the verification objective: exclude findings that aren't actually exploitable (Ch 1, Ch 5).

**Preconditions** — severity factor: what must be true to trigger the bug (non-default setting, feature flag, timing window) (Ch 6).

**Proof of concept (PoC)** — a script, crashing input, or failing test that demonstrates a vulnerability; the basis of the true-positive rule (Ch 3, Ch 5).

**Reachability** — severity factor: can an attacker reach the code from a real entry point, or is it internal-only? (Ch 6).

**Recall** — the discovery objective: find as many vulnerabilities as possible, even unlikely ones (Ch 1, Ch 4).

**Root cause vs. call site** — fix the underlying cause, not one occurrence; variants live elsewhere (Ch 6, Ch 7).

**Sandbox** — isolated environment that both protects systems and proves exploitability by running PoCs (Ch 3).

**Shostack's four questions (4QuestionFrame)** — What are we building? What can go wrong? What are we doing about it? Did we do a good job? (Ch 2).

**Snapshot** — a saved clean sandbox state loaded at the start of each run for reproducibility (Ch 3).

**Trust boundary** — the line between trusted and untrusted input; misunderstanding it is the #1 false-positive cause (Ch 2).

**Triage** — deduplicating by root cause and assigning severity/priority to confirmed findings (Ch 6).

**THREAT_MODEL.md** — a threat-model file kept in the repo and updated as code changes; read by discovery and triage agents (Ch 2).

**Validation ladder** — patch checks in cheapest-first order: build → reproduce → regressions → re-attack (Ch 7).

**Variant analysis** — searching for the same bug pattern (other call sites) and same bug class (similar vulns) after a fix (Ch 7).

**Verification** — independently confirming exploitability; must be isolated from discovery (Ch 5).

**Vulnerability class** — a category of bug (e.g. SQL injection, SSRF) used to scope discovery and cluster past bugs (Ch 2, Ch 4).
