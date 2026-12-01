# makefun-tiny-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/alfeindumalang/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/alfeindumalang/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: negamax alpha-beta with iterative deepening, transposition table, PVS, late-move reductions and futility pruning, on a fixed node budget (never a wall clock). English draughts — compulsory capture, multi-jump, crowning ends the move. Standard library only, fully deterministic.

## How it works

The board is a bytearray of the 32 dark squares: 0 empty, 1 black man, 2 black king, 3 white man, 4 white king. Step and jump neighbours are precomputed tables, so move generation is a lookup plus a recursive walk for multi-jumps; when any jump exists, quiet moves are never generated.

The rules are English draughts: a jump that can continue must continue with the same piece, crowning ends the move, kings do not fly, 40 quiet plies draw, 400 plies cap the game. Evaluation, from the side to move: man 100, king 175, plus piece-square terms for advancing men, centre, back-rank guard and king centralisation, plus a trade term that grows as pieces leave the board.

Search is negamax alpha-beta with iterative deepening until the node budget runs out. A transposition table keyed on board, side and quiet-ply count reuses earlier work; moves are ordered table move first, then captures by victim value, then killer moves and the history heuristic. Quiescence searches captures only; PVS probes late moves through a narrow window, late quiet moves at depth 3+ are searched one ply shallower, and futility pruning cuts hopeless shallow nodes. The 40-ply draw uses contempt: prefer a draw when behind, avoid one when ahead.

There is no clock anywhere. Each move gets a fixed node budget — 12,000 nodes with more than 10 pieces on the board, 20,000 with 7–10, 30,000 with 6 or fewer — so the same trial replays the same moves. The driver talks HTTP to the game server and falls back to the first legal move if a move is rejected.

## Practice results

Local practice trials, scored by the kit:

| version | trial-0 | trial-1 |
|---|---|---|
| v5 final | 1256 | 1144 |

Mean across both trials: 1200 Elo. House ladder for reference: depth-6 1087, depth-8 1235, nodes-32k 1285; the house baseline sits around 1160. Clock: 220–226 seconds of the 360-second trial clock, about 61–63%.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
