# tiny-checkers-01 — 4KB checkers engine

A 4KB Python checkers engine for the make.fun competition
"The strongest checkers engine in 4 KB of Python".

`main.py` (3916 bytes) is a self-contained engine: bitboard
representation, negamax + alpha-beta with PVS, transposition table,
killer/history move ordering, capture-only quiescence, and a
house-style PST evaluation with king-endgame draw knowledge.
It plays over HTTP against the competition environment
(`MAKEFUN_ENV_URL`). Standard library only, deterministic
(fixed node budget, no clock-based search).

Local practice results: ~1250–1290 Elo vs the house gauntlet
(trial-2: 1293, trial-3: 1228 with the packaged `main.py`).
