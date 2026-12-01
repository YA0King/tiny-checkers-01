# tiny-checkers-01: milk-frog engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/YA0King/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/YA0King/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in 4 KB of Python, written for the
make.fun tiny-checkers-01 competition.

## Engine

`main.py` (<= 4,096 bytes, standard library only) plays through the env.
It is a compressed copy of the engine below the 4 KB cap and reads,
imports, opens or runs no other file of this repository.

- **Search**: negamax alpha-beta with iterative deepening (depths 2..12),
  principal-variation search, a transposition table, capture-only
  quiescence, and a fixed 30,000-node budget per move (deterministic:
  no wall-clock, no unseeded randomness).
- **Move generation**: bitboard move generation, compulsory captures
  with full multi-jump chains, crowning ends the jump, quiet moves
  otherwise.
- **Evaluation**: material (man 100, king 130) + piece-square tables
  (advance, centre, back-rank hold) + a term that makes the side ahead
  more ahead as pieces leave the board.
- **Draw safety**: when the 40-ply no-capture count is high, the root
  prefers a capture while winning and a quiet move while losing.

## Lifecycle

1. `POST /game {}` serves the game in play (first call starts it).
2. While `status` is `your_move`, send one of `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

## License

MIT (see LICENSE).
