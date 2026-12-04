[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mumuAP/tiny-checkers-solver/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mumuAP/tiny-checkers-solver/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny checkers engine

An English-draughts engine in one Python file: principal-variation alpha-beta
over a bitboard, iterative deepening under a fixed node budget, a transposition
table, killer moves and a forced-capture extension.

`main.py` is the entrypoint and the whole engine, 2,749 bytes: it is
`engine.py` (the readable source, 6,842 bytes, not committed) packed by
`makefun compress` into an LZMA stub. `engine.py` is the code to read.

## How it plays

- Board: the 32 dark squares as a bitboard; moves and jumps shifted in bulk.
- Search: negamax, PVS, a hash table keyed on the position and the
  no-capture counter, killers, captures ordered by the value they take.
  A position with a capture to make is searched on past the nominal depth.
- Evaluation: material, a piece-square table for men and kings, and a term
  that widens a material lead as pieces come off.
- Budget: a fixed node count per trial (24M), spread over the games that are
  left, and a per-move cap. Never a clock, so a replay plays the same moves.

## Locally

    node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process

Repack after editing the source, from this directory:

    node <kit>/cli/makefun.mjs compress engine.py --out main.py

MIT, see LICENSE.
