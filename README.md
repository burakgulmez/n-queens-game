# ♛ N-Queens Game

A browser version of the N-Queens puzzle: place N queens on an N×N board so that no queen attacks another.

**Play:** https://burakgulmez.github.io/n-queens-game/

## How to play

1. Pick a board size (4×4 to 12×12, default 8×8) and press **Start game**.
2. Click a square to place a queen; click a queen again to remove it.
3. When two queens share a row, column or diagonal:
   - both turn red and a red line joins them,
   - the message box explains which queens conflict and why (e.g. *a8 and c6 are on the same diagonal*).
4. Attacked squares are tinted red, and the game warns you when there are not enough safe squares left.
5. Place all N queens with no conflicts to solve the puzzle.

**Undo**, **Clear** and **Change size** buttons are also available.

## Running locally

It is a single file with no dependencies: open `index.html` in a browser.
