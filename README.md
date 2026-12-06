# Tiny Checkers

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/laviemphaikhong-dot/tiny-checkers/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/laviemphaikhong-dot/tiny-checkers/reward.svg)

A checkers engine for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is a self-contained English-draughts engine (Python 3.13,
stdlib only): bitboard move generation, negamax search with alpha-beta
(PVS), a transposition table, capture quiescence, killer/history move
ordering and iterative deepening under a fixed per-move node budget —
never a clock — so every move is a pure function of the position, the
game history and the trial seed, and replays reproduce byte for byte.
The evaluation combines material (man 100, king 155) with advancement,
centre, edge and back-rank-guard piece-square terms and a trade term,
maintained incrementally as moves are made.

The committed `main.py` is the LZMA-compressed form of the engine source,
produced with the kit's official `makefun compress` command; it unpacks
and runs itself, and counts 4,010 of the 4,096 allowed bytes.
