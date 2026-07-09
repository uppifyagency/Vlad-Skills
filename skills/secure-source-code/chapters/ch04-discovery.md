# Chapter 4: Discovery — Rich Context, Shorter Prompts, Useful Tools

## Core Idea
Discovery optimizes for **recall**: find as many vulnerabilities as possible, even unlikely ones. Give the agent rich context it can load on demand, keep prompts *short*, give it real tools, and partition the search space instead of brute-forcing more agents.

## Frameworks Introduced
- **Shorter prompts win (counterintuitively).** Prescriptive checklists *reduce* the model's creativity and produce fewer novel bugs. Three prompting tips:
  - **Provide the goal and context** — the *why* (why you're scanning), *what* (what a finding that matters looks like, what system is scanned); leave the *how* to the model.
  - **Optionally target a vulnerability class** — describe the class, what it does, and where it tends to live, so the model recognizes it in your codebase (guided by prior CVEs or the language).
  - **Define the output** — a structured report with predefined fields, ordered so reasoning builds field by field (e.g. rationale → finding → impact → severity). Include an **escape hatch** so the model can exit early on weak findings.
- **Partition → fan-out → system pass** (avoid duplicate shallow bugs):
  1. First pass partitions the search space (by attack surface, endpoint, or component).
  2. Feed partitions to **parallel discovery agents** so they don't converge on the same bugs.
  3. Run a **system-level pass** that takes partition-level findings as context.
- **Give and let it build tools**: grep/glob to read the codebase; security-specific tools (SAST scanners, fuzzers); ask the model what tools it needs and provide them; let it write tools it needs.

## Key Concepts
- **Recall focus**: report even unproven findings (flagged as such) to keep recall high; don't self-censor here.
- **Live-system tools**: giving the agent tools to send requests, check responses, and query traffic logs let it test each candidate against the running app — one pentest team's true-positive rate rose to ~100%.

## Mental Models
- Think "give the model a great day-one onboarding (threat model, architecture docs, past scans), then get out of its way."
- Partitioning is how you scan codebases too large to cover whole, and how you avoid N agents finding the same shallow bug.

## Anti-patterns
- **Brute-force horizontal scaling**: "We initially tried to just horizontally scale and send more agents, but saw limiting returns." Another team got "tons of issues" that were mostly duplicates.
- **Over-prescriptive prompts**: long checklists narrow what the model tries and kill novel findings.
- **Making discovery also verify**: causes self-censoring of true positives (see ch05).

## Key Takeaways
1. Load context on demand: threat model, architecture docs, past-scan results.
2. Keep the prompt short — goal + context + output format; let the model choose method.
3. Ask for a structured report with an early-exit escape hatch for weak findings.
4. Partition first, fan out per partition, then do a system-level pass.
5. Provide search + security tools and let the agent build its own; if a sandbox exists, have it build a PoC (script, crashing input, failing test) — and still report unreproduced findings as *unproven*.

## Connects To
- **Ch 2 (Threat model)**: scope/partition input.
- **Ch 3 (Sandbox)**: where PoCs get built/run.
- **Ch 5 (Verification)**: consumes discovery's structured findings + PoCs.
- **External**: `vuln-scan` skill — reads `THREAT_MODEL.md`, partitions into focus areas, fans out parallel review agents.
