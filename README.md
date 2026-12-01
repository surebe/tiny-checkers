# Tiny checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/surebe/tiny-checkers/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/surebe/tiny-checkers/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine (English draughts) in 4,096 bytes of Python for the
[make.fun bounty](https://make.fun/c/tiny-checkers-01-run-20261201):
alpha-beta with capture quiescence, transposition table, killer moves
and history ordering, persistent across moves, and a material +
piece-square evaluation — packed with lzma into `main.py`.

It plays up to 24 games a trial against the house ladder through the
env at `MAKEFUN_ENV_URL`, searching a fixed 16,000 nodes a move
(never a clock, so replays match).
