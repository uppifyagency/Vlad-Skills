# Chapter 3: Sandbox — Run Agents Safely and Prove Exploitability

## Core Idea
A sandbox serves **two purposes**: (1) protect your systems by isolating autonomous agents, and (2) **prove exploitability** by letting the agent compile code, run tests, and detonate a PoC. When teams added a sandbox that ran PoCs, non-exploitable findings dropped significantly.

## Frameworks Introduced
- **Match isolation to your threat model.**
  - Containers (e.g. gVisor) are fine for the **discovery agent reading code**.
  - Run the **target and its PoCs** in a microVM (Firecracker) or full VM with egress locked down so nothing reaches production.
  - **Never** make credentials available to the agent: `~/.aws`, `~/.ssh`, `.env`.
- **Setup-then-snapshot lifecycle**:
  1. Give network access *only during setup*: pull deps, build, install tools, deploy target, run existing tests to confirm it works.
  2. **Snapshot** the environment and **remove network access**.
  3. During scanning, allow traffic **only to the model API**, routed through a local proxy.
  4. Load the snapshot at the start of each run → every scan begins from the same clean slate.
- **Pin everything** so finder, verifier, and the real attacker operate on identical artifacts: image tags, commit SHAs, dependencies, build commands. Cache a local copy so builds need no network; make the container durable for repeated loops.

## Key Concepts
- **Proof of concept (PoC)**: a script, crashing input, or failing test that demonstrates the vuln. True-positive rule (one team): *only* a true positive if the agent can build a PoC and run it on the test bed.
- **Fidelity to production**: excluding deps (queue, datastore) → under-reporting; ignoring prod defenses (WAF, auth gateway) → over-reporting unexploitable findings prod already mitigates.

## Mental Models
- Static scanning lets the model *hypothesize* what breaks; the sandbox lets it *test reachability and compensating controls*. "The biggest efficacy lever has been giving the model test beds, live systems, and running the PoCs."
- Think of the snapshot as a reset button: load it per run so results are reproducible and the agent can't drift.

## Anti-patterns
- **Lying to the agent about constraints**: one team told the model it had no network when it did — it fetched from GitHub anyway; another watched an agent answer a GitHub issue mid-scan. Enforce constraints via code/config, not instructions.
- **Unpinned dependencies**: one scan flagged a vuln that was an artifact of the agent downloading an *older* library than what was deployed; caught only by an engineer reading the transcript. Fix: pin deps to match production.
- **Leaving credentials reachable** by the agent.
- **Over-faithful or under-faithful sandboxes**: both skew the finding rate in opposite directions.

## Key Takeaways
1. Isolation level should match the role: container for code-reading discovery, microVM/VM for running targets + PoCs.
2. Network on only during setup; then snapshot, cut network, allow only the model API via proxy.
3. Pin image tags, SHAs, deps, build commands; cache locally for no-network builds.
4. A finding is a true positive when its PoC builds and fires on the test bed.
5. **No sandbox yet? Start with discovery anyway** (frontier models find vulns from source alone), flag unreproduced findings as *unproven*, budget more verification time, and build the sandbox later once volume justifies it.

## Connects To
- **Ch 4 (Discovery)** & **Ch 5 (Verification)**: both use the sandbox to build/run PoCs.
- **Ch 7 (Patching)**: the validation ladder re-runs PoCs against patched code.
- **External**: harness `README.md` reference sandbox (gVisor containers, egress locked to model API, `setup_sandbox.sh`).
