# Tiny checkers engine — 4 KB of Python

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/YA0King/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/YA0King/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python,
built for the make.fun tiny-checkers-01 competition. `main.py` is the whole
engine: a compressed payload (lzma + base85) that unpacks to the search.

## Design

- **Board**: three bitboards — black pieces, white pieces, kings. Squares
  0–31 are the dark squares, rank by rank from Black's side.
- **Move generation**: per-square neighbour/jump tables, capture DFS on
  bitboards with no board copies (new boards are integer XORs).
- **Evaluation**: man 100, king 130, house piece-square terms, plus a trade
  term that rewards the side ahead in material as pieces come off.
- **Search**: negamax alpha-beta with principal variation search (PVS),
  iterative deepening over depths 2, 4, 6, 8, 10, 12, a transposition
  table, capture-only quiescence, and a fixed budget of 30,000 nodes per
  move — deterministic, no clock, no randomness, no model calls.
- **Driver**: talks to the env over HTTP (`/game`, `/move`), plays the
  house ladder one game after another, and avoids the 40-ply no-capture
  draw while ahead.

## Files

- `main.py` — the engine (4,016 bytes, standard library only)
- `LICENSE` — MIT
