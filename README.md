[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/041512/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/041512/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01 — 4KB checkers engine

A 4KB Python checkers engine for the make.fun competition
"The strongest checkers engine in 4 KB of Python".

Entry for the [make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201) ($250 in USDC).

`main.py` (3812 bytes) is a self-contained engine: bitboard
representation, negamax + alpha-beta with PVS and LMR, transposition table,
killer/history move ordering, capture-only quiescence, and a
house-style PST evaluation with king-endgame draw knowledge.
King premium tuned to 35 (king = 135, trade term decoupled to the
v12 material definition). It plays over HTTP against the
competition environment (`MAKEFUN_ENV_URL`). Standard library only,
deterministic (fixed node budget, no clock-based search).

Local practice results: ~1290–1360 Elo vs the house gauntlet
(v18b mean 1333 over trials 0/1/2 @ 20000 nodes; packaged
`main.py` trial-2: 1318).
