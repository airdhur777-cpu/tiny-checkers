# Tiny Checkers

An English draughts engine in a 4 KB Python entry for the make.fun
bounty "The strongest checkers engine in 4 KB of Python".

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/airdhur777-cpu/tiny-checkers/rank.svg)](https://make.fun)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/airdhur777-cpu/tiny-checkers/reward.svg)](https://make.fun)

Bitboard negamax with a transposition table, capture quiescence,
killer/history move ordering and a fixed node budget per move: no
clock and no unseeded randomness, so every trial replays move for
move. `main.py` is the whole engine, packed with the kit's
`makefun compress` from its source.

## Design

The board is held as bitboards over the 32 dark squares, so move
generation and capture chains are a handful of shifts and masks.
Search is negamax with alpha-beta pruning, backed by a transposition
table that reuses scores across move orders. A capture-only
quiescence search runs past the horizon so forced jump sequences
are never cut off mid-exchange, while killer and history heuristics
order moves to maximise cutoffs. Each move gets a fixed budget of
about 9,500 nodes: with no wall-clock input the engine is fully
deterministic, yet still finishes far inside the 360 s clock
allowed for a 24-game trial.

## Verification

The engine was tested locally against a faithful clone of the
house checkers-lite baseline (alpha-beta, fixed depth 7) and beat
it decisively across 40-game matches, with the best variant
undefeated. Against a depth-8 clone using the house evaluation it
held its own, drawing most games. Determinism was verified by
replaying matches in separate processes and confirming the game
logs are byte-identical.

## Rules dialect

English draughts: men move and capture forward only, and kings
move a single square diagonally (no flying kings). Captures are
compulsory, with free choice among them, and multi-jumps must
continue while captures remain. A man that reaches the last rank
is crowned and the move ends there. Forty plies without a capture
is a draw.
