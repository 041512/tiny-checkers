[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/041512/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/041512/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01 — 4KB checkers engine

A 4KB Python checkers engine for the make.fun competition
"The strongest checkers engine in 4 KB of Python".

Entry for the [make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201) ($250 in USDC).

`main.py` (3661 bytes) is a self-contained engine: bitboard
representation, negamax + alpha-beta with PVS and LMR, transposition table,
killer/history move ordering, capture-only quiescence, and a
house-style PST evaluation with king-endgame draw knowledge.
Promotion-exit term: a man on the penultimate rank scores its full
advance (16) only if a forward-diagonal step to the crowning rank is
empty; a fully blocked man scores 8. It plays over HTTP against the
competition environment (`MAKEFUN_ENV_URL`). Standard library only,
deterministic (fixed node budget, no clock-based search).

Local practice results: v18 beats v12 by +4.0 over 200 confirmation
games (86.0 vs 82.0, same 100 new ballots, mixed opponents 32k /
depth-8 / 125k); packaged `main.py` kit trials pending.
