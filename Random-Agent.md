The first iteration of this investigation is to simply use a random choice for the agent move. The random cell selection will simply be a random choice of the available positions in the grid. This game is played between 2 agent instances, each making an independent choice about where to place their X or O.

Running 3 passes of 100 games using this random algorithm gives the following results:

    --- Summary ---
    X Wins = 48
    O Wins = 26
    Draws = 26
    --- Summary ---
    X Wins = 46
    O Wins = 25
    Draws = 29
    --- Summary ---
    X Wins = 45
    O Wins = 27
    Draws = 28

Running 3 passes of 1000 iterations:

    --- Summary ---
    X Wins = 520
    O Wins = 238
    Draws = 242
    --- Summary ---
    X Wins = 512
    O Wins = 261
    Draws = 227
    --- Summary ---
    X Wins = 538
    O Wins = 232
    Draws = 230

As you can see the results are fairly consistent in that the agent never gets any better and the wins are usually tipped in the favour of who ever goes first - which is always X in this case.

If the agent was to improve after every game more and more games would end in a draw as each agent learns to play.