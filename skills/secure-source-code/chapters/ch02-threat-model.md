# Chapter 2: Threat Model — Define What Counts as a Vulnerability

## Core Idea
The #1 cause of false positives is the model not understanding your **trust boundaries**. Decide what counts as a vulnerability *before* scanning. When the threat model is well-defined, findings were "exploitable 90% of the time."

## Frameworks Introduced
- **Two-step threat modeling: Bootstrap → Interview.**
  - **Bootstrap from code, docs, vuln history**: feed the model what you'd give a new security engineer on day one — architecture docs, wikis, entry points, git history, past vulns. Ask it to produce a threat model covering **system context, assets, entry points, trust boundaries**. Then have it cluster past bugs into relevant **vulnerability classes**, and document what you do/don't care about and *why*.
  - **Interview a system owner** (optional but valuable): adds context the model can't get from code/docs. Run bootstrap first so the interviewee starts from a draft, not scratch.
- **Shostack's four questions** (the 4QuestionFrame) — structure the interview:
  1. What are we building?
  2. What can go wrong?
  3. What are we doing about it?
  4. Did we do a good job?
- **Bug-shape hints (the "cheat-code")**: review past CVE / security-fix commits, distill into "bug-shape" hints, and ask the model two questions: *Was the fix complete?* and *Was it applied everywhere else?* One team found three exploitable issues in an hour this way. "'What have people exploited in the past' is a much easier cheat-code than 'find me vulnerabilities.'"

## Key Concepts
- **Trust boundary**: the line between trusted and untrusted input; mis-set, it causes both false positives and under-reporting.
- **THREAT_MODEL.md**: a threat-model file kept in the repo, updated as code changes; the discovery agent reads it first to skip known non-issues.
- **Dependency security policies**: many OSS projects publish them (e.g. vLLM `security.md`, SQLite "Defense Against the Dark Arts", ImageMagick policy). Consider them directly instead of rebuilding from scratch.

## Mental Models
- The model has "good context of the code, but not good context of *us*." Your job is to supply the "us" via the threat model.
- Use the threat model in **two places**: in **discovery as scope** (partition, prioritize, skip out-of-scope) and in **triage as a filter** (calibrate severity to your environment).
- "Name what is trusted." If you trust config files or authenticated clients, *write it down* — that's what separates non-exploitable bugs from real exploits.

## Anti-patterns
- **Letting the model guess trust boundaries**: it may assume a client sends corrupted values (false positive) or that an internet-facing service is internal-only (under-reporting).
- **Dismissing reproducible findings as "false positives"** when they're really *out of threat-model scope*: one team had a 40% "FP" rate that was actually threat-model mismatch — the PoCs worked, but the bugs didn't fit the project's threat model.
- **Rebuilding a dependency's security policy from scratch** instead of reading the one they publish.

## Key Takeaways
1. Bootstrap a draft threat model from code + docs + git history + past CVEs, then refine via a Shostack-four-questions interview.
2. Mine past fixes into bug-shape hints; "was it complete? was it applied everywhere?" is high-yield.
3. Ship a `THREAT_MODEL.md` in the repo and keep it current.
4. Explicitly document what's trusted and what vuln classes you do/don't care about, with reasons.
5. The same threat model feeds both discovery (scope) and triage (severity filter).

## Connects To
- **Ch 4 (Discovery)**: threat model = scope/partition input.
- **Ch 6 (Triage)**: threat model = severity-calibration filter.
- **External**: Shostack's 4QuestionFrame; dependency `security.md` policies.
