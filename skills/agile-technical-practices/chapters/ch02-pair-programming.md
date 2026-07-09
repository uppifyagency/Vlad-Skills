# Chapter 2: Pair Programming

## Core Idea
Pair programming is a **disciplined** practice for shortening the feedback loop while writing code — not just two people at one keyboard. It assigns roles, defines switching strategies, and mandates breaks.

## Frameworks Introduced
- **Driver / Navigator roles**:
  - Driver — does the coding (types, moves mouse).
  - Navigator — reviews strategically, continuously asking: How will this fit the rest? Will it require changes elsewhere? Could we design this better? Any accidental mistakes?
- **Switch techniques** (force equal time in each role):
  - **Chess clock** — assign a time period per role; switch when it rings or at a natural break.
  - **Ping-Pong / Popcorn** — A writes a failing test, B makes it pass and writes the next failing test, A makes it pass… (pairs TDD with switching).
  - **Pomodoro** (Cirillo) — 25-min work, 3–5 min break; after 4 cycles, a 15–30 min break.
- **Strong-style pairing** (Llewellyn Falco): "For an idea to go from your head into the computer it MUST go through someone else's hands." Driver trusts the navigator, comfortable with incomplete understanding; defer the *why* until the idea is coded. Gateway to mob programming.

## Key Concepts
- **Broken feedback loop**: reviewing only *after* a task is finished (late code review) is a symptom. Pairing brings feedback in seconds.
- **Sustainable pace**: pairing is intellectually intensive; tiredness causes pair dysfunction.
- **Temporary window of trust** (Falco): when the driver doesn't trust the navigator, logic won't help — ask for trust explicitly.

## Mental Models
- Pairing = Lean thinking applied to code review: shrink the review loop from days to seconds, converge faster on quality.
- Use Ping-Pong or the chess clock as the *mechanism* for switching — don't rely on your partner to ask, they may be uncomfortable.

## Anti-patterns
- **Power imbalance**: using seniority/authority to impose decisions or make your pair uncomfortable.
- **Enforced pairing**: pairing should be a choice, not mandated.
- **No switch mechanism**: leads to one person driving forever.
- **Skipping breaks**: tiredness → decreased clarity and pair dysfunction.

## Key Takeaways
1. Real pairing requires structure (roles, switching, breaks) and high maturity.
2. Always have a *mechanism* to switch roles and to take breaks.
3. Strong-style pairing is the bridge to mob programming.

## Connects To
- **Ch3 (TDD)**: Ping-Pong is TDD-driven pairing.
- **Ch1**: a feedback practice, not a design practice.
