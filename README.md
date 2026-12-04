# tiny-checkers-bitboard-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ItzSudhan/tiny-checkers-bitboard-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ItzSudhan/tiny-checkers-bitboard-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in under 4 KB of Python: bitboard move generation, PVS alpha-beta with a transposition table, killers, history and late-move reductions, forced-capture extension, and a node budget (never a clock) so every replay is identical.

The evaluation is material plus piece-square values fitted to game results (logistic regression over recorded games), with a trade bonus and a 40-ply no-capture fade. In endings of 12 pieces or fewer with a piece to spare, the stronger side is paid for trading down and for bringing its kings next to the enemy's pieces, so won endings are pressed before the no-capture count runs out.

While the house thinks, the engine searches the house's position for a fixed number of nodes (pondering); the result never depends on timing. main.py is packed from the readable source with `makefun compress`.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1pww8frk&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
