# Observations
For each of the following except for part 1, you are recommended to set print result=False to
speed up the game runs. The final statistics will still be printed.  

1. Find the results of the (3, 3, 3), (4, 3, 3), and (4, 3, 4) games when both players employ alphabeta search (Xstrat=Ostrat=1). Brieﬂy explain whether these results are deterministic or if
they can change. Which player has an advantage in each game, if any, and why?  
**ANSWER:** Alpha beta search is a deterministic algorithm, therefore, when both players employ this
algorithm, the same outcome appears every time. In the case of:
a. (3, 3, 3) game, every game played ended in a draw.
b. (4, 3, 3) game, every game was won by ‘X’ player.
c. (4, 3, 4) game, every game played ended in a draw.
  
2. Suppose that X plays randomly (Xstrat=0) and O employs alpha-beta search. Simulate the
(3, 3, 3), (4, 3, 3), and (4, 3, 4) games with num games=10 and report the number of wins and
draws for each setting. Explain any diﬀerences you observe from those above.  
**ANSWER:** In the case of:
a. (3, 3, 3) game, every game was won by ‘O’ player.
b. (4, 3, 3) game, 8 games were won by ‘O’ player and 2 by ‘X’ player.
c. (4, 3, 4) game, every game played ended in a draw.
Player ‘O’ dominated the game as it employed a better strategy.  
3. Now suppose that X plays randomly while O uses MCTS (Ostrat=2) with rollouts=500 and
alpha=1. Simulate 10 each of the (3, 3, 3), (4, 4, 4), and (5, 5, 5) games. Report your fndings,
and explain why MCTS is able to handle the larger games while alpha-beta search cannot.  
**ANSWER:** In the case of:
a. (3, 3, 3) game, 7 games were won by ‘O’ player and 3 games ended in a draw.
b. (4, 4, 4) game, 4 games were won by ‘O’ player and 6 games ended in a draw.
c. (5, 5, 5) game, every game was won by ‘O’ player.
MCTS algorithm can handle larger games as it has lower time complexity, and it relies on
statistical inference rather than exhausting all possible game states before making the next
move.
4. For the final matchup, let’s have X use alpha-beta search and O use MCTS in the (3, 3, 3)
game. Run 10 games for each of alpha=1 and alpha=5. Which value seems to lead to
more “optimal” games? (If it is not conclusive, try increasing alpha to 10 or 20, or increase num games.) Brieﬂy explain what we can conclude about the role of exploration in the
performance of MCTS in this context.  
**ANSWER:** In the case of:
a. alpha = 1, 5 games were won by ‘X’ player and 5 games ended in a draw.
b. alpha = 5, 7 games were won by ‘X’ player and 3 games ended in a draw.
In the games where alpha = 5, compared to the games where alpha = 1, the ‘O’ player tended to
explore alternative strategies in the tree more. The optimal value for alpha seems to be 1.
