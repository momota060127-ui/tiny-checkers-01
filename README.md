# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/momota060127-ui/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/momota060127-ui/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Standalone 8x8 English draughts engine built for the [tiny-checkers-01](https://make.fun/c/tiny-checkers-01-run-20261201) bounty.

## Design

- **Board**: 36-bit bitboards `(black, white, kings)` over the 32 dark squares via `s + ((s + 4) >> 3)` with ghost bits at 4, 13, 22, 31 for edge-safe `±4`/`±5` steps and `±8`/`±10` jumps.
- **Search**: Negamax with alpha-beta, PVS, iterative deepening (max depth 64, 15,000-node budget), 24-ply capture-only quiescence, 120,000-entry TT (mate-normalized, draw-horizon guarded), plus TT/capture/killer/crowning/history move ordering.
- **Evaluation**: Man 100, king 155, mate 10000 - ply, tempo +2, mobility +2/move, protected pieces +3/piece.
- **Determinism & size**: Deterministic search with no clock checks or randomness. Packed `main.py`: 4074 bytes.

## Usage

Set `MAKEFUN_ENV_URL` and run:

```bash
python3 main.py
```

## License

MIT, see `LICENSE`.
