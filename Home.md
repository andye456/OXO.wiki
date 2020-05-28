# ML OXO
## Introduction
Aim of this project is to get machine learning , e.g. Tensorflow to play OXO (Noughts and Crosses)(Tic Tac Toe).

The type of ML used in this problem will be Reinforcement Learning, specifically Q-Learning, a type of ML that can be applied to supervised learning. This is described in the references below.

The OXO problem can be solved by a fairly simple, but slightly unwieldy, lookup table that will give a score for the available moves given and reward for that move. This is explained and demonstrated very well in this link:

http://www.mscroggs.co.uk/menace/ 

This investigation will use a neural-network, this has the advantage that it should be a lot simpler to implement.

The stages of this demo are as follows:

1. Random selection from the Agent script
2. Random selection of a Q-Learning type algorithm
3. Q-Learning using a lookup table
4. Q-Learning using a Neural network
5. Expand the dimensions of the game.

## References
https://www.learndatasci.com/tutorials/reinforcement-q-learning-scratch-python-openai-gym/

https://medium.com/@carsten.friedrich/part-4-neural-network-q-learning-a-tic-tac-toe-player-that-learns-kind-of-2090ca4798d

https://medium.com/emergent-future/simple-reinforcement-learning-with-tensorflow-part-0-q-learning-with-tables-and-neural-networks-d195264329d0

https://gym.openai.com/docs/
## Summary
* Create a win detection algorithm.
* Get the state of current play - this will need to in a format that Tensorflow will understand.
* Use Q-Learning which is part of the Reinforced Learning family of algorithms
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

**Agent**
This is the algorithm that will decide where to place the piece. The agent will send an action then get an observation and reward.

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

## Jupyter Notebook on AWS in a Docker image
In my AWS run: 

    sudo docker run -it -p 8888:8888 tensorflow/tensorflow:nightly-py3-jupyter

This can be used to run the demo code and will be used to release a final demo of this technique.
