# ML OXO
## Introduction
Aim of this project is to get a machine learning technique, e.g. Tensorflow to play OXO (Noughts and Crosses)(Tic Tac Toe).
## Summary
* Create a win detection algorithm.
* Get the state of current play
* Add a O or X to the board
* Human vs CPU, CPU vs CPU
* Plot graph of success progress?
* Consider only 3x3 initially, code written to make it expandable to nxn grid.
## Design
### Classes
**Game**
This checks for a win after every move.
Returns the current grid
Inserts a X or O into the grid
Prints the grid (optional)

**RunGame**
This is the main game-loop, this will decide who's turn it is then call on the "player" to make a move passing them the current grid.

**Bot**
This is the algorithm that will decide where to place the piece.

**Human**
This offers the grid to the player and they input their move co-ordinates x,y
