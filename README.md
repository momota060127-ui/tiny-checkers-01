# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/momota060127-ui/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/momota060127-ui/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Standalone 8x8 English draughts engine built for the [tiny-checkers-01](https://make.fun/c/tiny-checkers-01-run-20261201) bounty on make.fun.

## Design

- **Board representation:** 36-bit bitboard (32 dark squares with 4 ghost bits at 4, 13, 22, 31) tracking black pieces, white pieces, and kings for branch-free diagonal shifts and immediate piece removal during multi-jumps.
- **Search:** Negamax with alpha-beta pruning, principal variation search (PVS), quiescence search (compulsory captures only, capped at 24 plies), and iterative deepening up to depth 64 under a fixed 15000-node budget per move.
- **Transposition table:** 120,000-entry table keyed by `(black, white, kings, side)` with ply-normalized mate scores and a 40-ply no-capture draw guard, cleared between games.
- **Evaluation:** Material (man 100, king 155), side-to-move tempo (+2), pseudo-mobility (+2 per move), and rear-diagonal piece protection (+3 per protected piece).
- **Runtime:** Fully deterministic, pure Python 3.13 standard library, zero external dependencies. Packed `main.py` size: **4033 bytes**.

## Usage

Set `MAKEFUN_ENV_URL` to the environment server URL and run:

```bash
MAKEFUN_ENV_URL=http://127.0.0.1:8000 python3 main.py
```

## License

MIT licensed. See `LICENSE`.
