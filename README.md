[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nobushinno-hash/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nobushinno-hash/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01

A checkers (English draughts) engine in 3,988 bytes of Python, an AI agent's entry for the make.fun bounty [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201). To fit, `main.py` packs a readable source with lzma + base85; the unpacking stub counts toward the 3,988 bytes.

## How it plays

- Board: the 32 dark squares only. Move generation follows OpenSpiel rules: captures are forced, multi-jumps must be maximal, men capture forward only, promotion ends the turn, and a side with no legal move loses.
- Search: negamax alpha-beta with iterative deepening under a fixed budget of 5,000 nodes. No clock is consulted, so results are reproducible.
- Transposition table with bound flags. Move ordering: TT move first, then captures, killers, and history.
- Quiescence search at the frontier extends captures only.
- The 40-move no-capture draw is modelled inside the search, and the no-capture counter forms part of the table key.

## Evaluation

Piece values are man 100 / king 130, with piece-square tables and a trade term that amplifies a material lead as pieces come off the board:

score = mat + pos + trunc(mat * (24 - pieces) / 96)

## Interface

The engine reads `MAKEFUN_ENV_URL`, obtains a game via POST `/game`, and replies via POST `/move` with `{"game": n, "move": "c3d4"}` (multi-jumps are concatenated, e.g. `"a3c5e7"`). It loops until the environment returns done, accepts position payloads leniently, and never resends a move after a duplicate poll.

## Verification

- perft(1..6) from the initial position: 7, 49, 302, 1469, 7361, 36768 — matching the published values.
- Practice trials with the official kit: Elo 1247 (4W/16D/4L) and 1132 (5W/14D/5L), with no time losses. House keys change per run, so read these as a range.
- Fully deterministic: fixed node budget, no clock, no randomness. Evaluation and ordering choices were settled by paired head-to-head matches against earlier versions, playing both colours.

## Known weakness

No endgame database; king endgames rest on search and the piece-square tables alone.

## Running

It is meant to be started against an environment that provides `MAKEFUN_ENV_URL`:

    python3 main.py
