# tiny-checkers-01

[![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/YA0King/tiny-checkers-01/rank.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/YA0King/tiny-checkers-01/reward.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the [make.fun](https://make.fun) tiny-checkers-01 competition.

`main.py` is the whole engine: bitboard move generation with compulsory multi-jumps, an incremental material + piece-square evaluation (man 100, king 130), and a negamax alpha-beta search with iterative deepening, a transposition table, PVS, a history heuristic for quiet-move ordering and capture-only quiescence, all under a fixed 12,000-node budget per move so every trial replays deterministically. Practice mean Elo 1160 over 7 trials.
