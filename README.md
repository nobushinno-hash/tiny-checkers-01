# Tiny Checkers — 4 KB English draughts engine

A deterministic checkers engine for the make.fun bounty
"tiny-checkers-01-run-20261201", written for this trial only.
`main.py` (3,988 bytes) is an lzma+base85 packed form of a readable
source (unpacker included in the count, as the rules require).

## How it plays

- Board: the 32 dark squares; full legal move generation for English
  draughts as OpenSpiel plays them — forced captures, maximal
  multi-jump sequences, men capture forward only,
  crowning ends the move, no legal move loses.
- Search: negamax alpha-beta, iterative deepening under a fixed
  node budget (5,000 nodes per iteration, never clock-based, so
  replays reproduce exactly). Root moves are reordered
  previous-best-first and searched with a narrowed alpha window.
  Transposition table with bound flags; the table's best move is
  tried first, then captures by value taken, then killer moves,
  then history-ordered quiet moves. Capture-only quiescence at
  the frontier. The 40-ply no-capture draw is modelled in search:
  the no-capture count (read from the env position or replayed
  history, and part of the table key) scores 0 once it reaches 40.
- Evaluation: material (man 100, king 130) plus piece-square
  tables — advancement and centre for men with a home-rank guard
  bonus, centre weighting for kings — and a trade term that
  amplifies the material lead as pieces leave the board:
  score = mat + pos + trunc(mat * (24 - pieces) / 96).

## Interface contract (as implemented)

The program reads `MAKEFUN_ENV_URL`, POSTs `/game` for the game in
play, computes the move for the side to move, and POSTs `/move`
with `{"game": n, "move": "c3d4"}` (squares the piece stands on,
multi-jumps concatenated, e.g. `a3c5e7`), looping until the env
answers `done`. Position handling is deliberately tolerant: it
accepts a position string (32/64 chars), a checkers FEN, a square
list, or a piece dict under the usual field names, and otherwise
replays the `moves` history from the standard start (or a supplied
start position). Duplicate-state polls are detected, so no move
is sent twice for one position.

## Verification

- Move generation verified by perft: perft(1..6) from the start
  position = 7, 49, 302, 1469, 7361, 36768, matching the published
  table for these rules.
- Kit grade-local (official kit, 2026-12-06) for an early version:
  24 games, 3 W / 15 D / 6 L, Elo 917.
- Local practice trial-0 runs against the kit env (official
  scorer) for the final version: Elo 1247 (4 W / 16 D / 4 L,
  against depth-8 and nodes-32k opposition) and Elo 1132
  (5 W / 14 D / 5 L), no time losses, about 253 s wall per trial.
  The house key varies per practice run, so treat the figures
  as a range.
- Determinism: fixed node budget, no clock, no randomness;
  repeated `think` calls on the same position agree.
- Evaluation and ordering choices were settled by paired
  head-to-head matches (each ballot played as both colours)
  against the previous best version, not by single runs.

## Known weaknesses

- No endgame tablebase; king endings rely on search + PST.
