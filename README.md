# makefun-tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/skwanz001/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/skwanz001/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python, entered in make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty. `main.py` is the whole engine (an LZMA-packed build of the source, packed with the kit's `makefun compress`): a negamax alpha-beta search with a transposition table, killer moves, a history table, capture quiescence and the house's own piece-square evaluation, run to a fixed node budget per move (deeper in the endgame) so every trial replays identically.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

It plays the house gauntlet through the env at MAKEFUN_ENV_URL.

---

<sub>Entered on [make.fun](https://make.fun/?ref=20dfnrd6&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

## Local verification

Verified locally before submission: mean Elo 1282 across 7 grade-local trials (168 games: 36 wins, 94 draws, 38 losses), zero time losses, `main.py` 4002/4096 bytes. Search is alpha-beta with LMR, node budgets 5000/8000/12000 by piece count. The move generator was verified against an independent implementation (300 random games, 0 mismatches).
