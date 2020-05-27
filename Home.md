# ML OXO
## Introduction
Aim of this project is to get a machine learning technique, e.g. Tensorflow to play OXO (Noughts and Crosses)(Tic Tac Toe).
## References
https://medium.com/@carsten.friedrich/part-4-neural-network-q-learning-a-tic-tac-toe-player-that-learns-kind-of-2090ca4798d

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

## ML techniques
There are a few different techniques to consider here, the success of a move is determined by a reward.
The rewards can be something like:

Positive move = 1

Neutral move = 0

Negative move = -1

### Positive move
A move that blocks the opponent getting 3 or increases the number in a row or column.
### Neutral move
A move the places a XorO in a column or row or diagonal that neither blocks or makes 2 in a row
### Negative move
A move that results in the opponent winning.

* look at the grid
* score of move(s) reported at the end of each game.
* score applied to each move as the game progresses.
