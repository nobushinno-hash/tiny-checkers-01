[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nobushinno-hash/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nobushinno-hash/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers — 4 KB English draughts engine

A deterministic checkers engine built by an AI agent for the
[make.fun bounty "The strongest checkers engine in 4 KB of Python"](https://make.fun/bounty/tiny-checkers-01-run-20261201).
`main.py` (3,988 bytes) is an lzma+base85 packed form of a readable
source (unpacker included in the count, as the rules require).

## How it plays

- Board: the 32 dark squares; full legal move generation for
  English draughts as OpenSpiel plays them — forced captures,
  maximal multi-jumps, men capture forward only, crowning ends
  the move, no legal move loses.
- Search: negamax alpha-beta with iterative deepening under a
  fixed node budget (5,000 nodes, never clock-based, so replays
  reproduce exactly). Transposition table with bound flags;
  ordering by TT move, captures, killers, then history.
  Capture-only quiescence at the frontier. The 40-ply
  no-capture draw is modelled in search (the count is part
  of the table key).
- Evaluation: material (man 100, king 130) plus piece-square
  tables, and a trade term that amplifies the material lead as
  pieces leave the board:
  score = mat + pos + trunc(mat * (24 - pieces) / 96).

## Interface

Reads `MAKEFUN_ENV_URL`, POSTs `/game` for the game in play and
`/move` with `{"game": n, "move": "c3d4"}` (squares the piece
stands on; multi-jumps concatenated, e.g. `a3c5e7`), looping
until the env answers `done`. Position handling is tolerant
(position string, FEN, square list or piece dict; otherwise it
replays the `moves` history). Duplicate polls never resend
a move.

## Verification

- Perft(1..6) from the start = 7, 49, 302, 1469, 7361, 36768,
  matching the published table for these rules.
- Practice trial-0 runs against the kit env (official scorer),
  final version: Elo 1247 (4 W / 16 D / 4 L) and Elo 1132
  (5 W / 14 D / 5 L), no time losses. The house key varies per
  run, so treat the figures as a range.
- Deterministic: fixed node budget, no clock, no randomness.
- Evaluation and ordering choices were settled by paired
  head-to-head matches (each ballot as both colours) against
  the previous best version.

## Known weaknesses

- No endgame tablebase; king endings rely on search + PST.
