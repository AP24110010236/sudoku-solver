# Sudoku Solver

A command-line C++ program that solves any valid 9x9 Sudoku puzzle.

## Algorithm

Uses **backtracking** — scans for the first empty cell, tries digits 1–9, checks for conflicts in the row/column/3x3 box, and recurses. If a digit leads to a dead end, it backtracks and tries the next one.

## Build

```bash
g++ -o sudoku main.cpp board.cpp solver.cpp
```

## Run

```bash
./sudoku
```

Enter 81 digits when prompted (use `0` for empty cells, left-to-right, top-to-bottom):

```
Enter 81 digits (0 for empty): 530070000600195000098000060800060003400803001700020006060000280000419005000080079
```

Sample puzzles of varying difficulty are in `sample_puzzles.txt`.
