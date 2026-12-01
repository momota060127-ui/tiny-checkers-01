# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/momota060127-ui/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/momota060127-ui/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4KB Python checkers engine (8x8 English draughts) for make.fun's tiny-checkers-01 bounty: 36-bit bitboard, negamax + alpha-beta + PVS, quiescence search, iterative deepening with a fixed 15,000-node budget, transposition table. Deterministic, pure standard library, no model calls.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8123 python3 main.py
```

`main.py` is the compressed entry (4,063 bytes, built with `node cli/makefun.mjs compress engine.py --out main.py`). `engine.py` is the readable source. The engine speaks the make.fun environment protocol (`POST /game`, `POST /move`) and plays until the trial is done.

---

<sub>Entered on [make.fun](https://make.fun/?ref=tavf8975&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
