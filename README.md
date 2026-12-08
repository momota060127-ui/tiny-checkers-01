# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/momota060127-ui/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/momota060127-ui/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Standalone 8x8 English draughts engine built for the [tiny-checkers-01](https://make.fun/c/tiny-checkers-01-run-20261201) bounty using only the Python 3.13 standard library.

## Design

- **Bitboards**: 36-bit `(black, white, kings)` layout with ghost bits 4, 13, 22, 31; +/-4 and +/-5 shifts handle all diagonal steps and edge masking, with DFS multi-jump generation.
- **Search**: Negamax, alpha-beta, PVS, root aspiration (+/-40 from depth 4), iterative deepening to depth 64, and 24-ply capture quiescence. Position-dependent node budgets: 11000 (>=18 pieces), 16000 (10-17), 22000 (<10). 120000-entry TT (mate-normalized, draw-safe when `no_cap + depth >= 40`), 2 killers/ply, and history ordering.
- **Eval & Determinism**: 100/man, +55/king, 3/supported piece, 3/pseudo-move mobility, `M*(24-P)/80` conversion, +2 tempo. Fully deterministic (no clock or RNG). Packed `main.py`: 3971 bytes.

## Usage

```bash
MAKEFUN_ENV_URL=http://127.0.0.1:8000 python3 main.py
```

## License

MIT, see LICENSE.