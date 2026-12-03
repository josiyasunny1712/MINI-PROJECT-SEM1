# Tic-Tac-Toe: Two-Player Console Game in C

**FOCP-I (C Programming) Mini Project**

**Team:** Quadtrix (Section E)

**Repository:** https://github.com/NJ-NishthaJoshi/Project_Tic_Tac_Toe

**Team Members:**

| S.No | Name | Roll No. | GitHub Profile |
|------|------|----------|----------------|
| 1 | Nishtha Joshi | 26CSU215 | https://github.com/NJ-NishthaJoshi |
| 2 | Josiya Sunny | 26CSU182 | https://github.com/josiyasunny1712 |
| 3 | Ishika Dayma | 26CSU219 | https://github.com/ishika2428 |
| 4 | Molika Anand | 26CSU206 | https://github.com/molikaanand |

## Description
A two-player Tic-Tac-Toe game for the console. The board cells are numbered 1 to 9; Player X and Player O take turns entering a cell number. The program detects wins (rows, columns, diagonals) and draws, and keeps a scoreboard.

## Features
- Menu-driven: Play Game, How to Play, View Scoreboard, Exit
- Instructions screen with the 1-9 cell layout
- Framed 3x3 board displayed after every move
- Input validation (letters, numbers outside 1-9, extra characters, taken cells)
- Win and draw detection
- Scoreboard (X wins, O wins, draws) and play-again option
- Enter `0` during a game to return to the menu

## How to Compile and Run
```
gcc -Wall Tic-Tac-Toe.c
./a.exe
```
On Windows (PowerShell) run `./a.exe`. On Linux/macOS the compiled file is `a.out`, so run `./a.out`.

## How to Play
Player X goes first, then Player O. Enter the number (1-9) of the cell you want. Three marks in a row, column or diagonal win. If the board fills up with no winner, it is a draw.

## Folder Structure
- `Tic-Tac-Toe.c`: source code
- `screenshots/`: output screenshots (menu, gameplay, results)
- `docs/`: completed Project Documentation Template
