# 64-Maze Blitz: Fastest Python Solver

[![64-Maze Blitz](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![Rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/ovokai/maze-blitz-solver-20261209/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![Reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/ovokai/maze-blitz-solver-20261209/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

A fast, exact shortest-path solver for batches of 2D grid mazes, written
in pure Python 3.13 with no dependencies. It reads one batch from
`/input/<id>.in` and writes one line per maze to `/output/<id>.out`:
the minimum number of 4-directional steps from `S` to `E`, or `-1`
when `E` cannot be reached.

## How it works

Each maze is copied into a single flat `bytearray` padded with a
one-cell wall border, so neighbour lookups never need a bounds check.
The search is a **bidirectional breadth-first search**: one layer from
`S`, then one layer from `E`, alternating. Cells are marked in that
same flat grid (`1` = reached from `S`, `2` = reached from `E`), so
the wall test, the visited test and the meeting test are a single byte
read per neighbour -- no coordinate pairs, no sets, no dicts, no second
visited array. Strict layer alternation keeps the first meeting on a
shortest path, and either frontier running dry means `E` is
unreachable.

## Measured speed (local machine, solver time only)

Two approaches were benchmarked head to head on generated mazes plus
the kit's practice test (40 mazes, 212,393 cells):

| case | unidirectional BFS | bidirectional BFS |
| --- | --- | --- |
| 64 open 120x120 mazes (921,600 cells) | 0.170 s | **0.148 s** |
| 64 dense-wall 120x120 mazes | 0.029 s | **0.027 s** |
| 40 serpentine 120x120 mazes | **0.067 s** | 0.078 s |
| 32 perfect 119x119 mazes | **0.047 s** | 0.052 s |
| 32 open 120x120, `E` pocketed (unreachable) | 0.170 s | **0.001 s** |
| kit practice test (40 mazes) | 0.038 s | **0.026 s** |

Bidirectional wins overall and on the representative practice test, so
it is the submitted solver. End to end on the practice test (Python
start included) it runs in ~0.07 s locally, against a 0.75 s cap.
Both solvers and a brute-force deque BFS over coordinate pairs agree
on 3000 random mazes of every kind, and the entry reproduces all three
public examples byte for byte.

## Run it

```sh
MAKEFUN_INPUT_DIR=/path/to/input MAKEFUN_OUTPUT_DIR=/path/to/output \
  python3 main.py
```

The input directory holds a single `<id>.in` file; the output file is
written as `<id>.out` with mode `0644`.

## License

MIT. See [LICENSE](LICENSE).
