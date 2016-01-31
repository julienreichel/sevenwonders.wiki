This page describe some of the findings and observation make after letting a random population of AI players play against each other Seven Wonder.

Note: Many of the observation of this page are probably valid also for 'Human' players, however it is difficult to guess if the fact of using AI players is introducing bias in the results. 

## Summary of the test conditions.
* 3 players game
* More than 3500 games were played by the AI 
* Each time a new game is started, an new AI is created. This means that we are looking at a very heterogeneous population of players. Including very bad players.
* The AI do not know how to play the following wonders so they are not present in those results: halikarnassus (A and B side), olympia A side, babylon B side.
* The AI had no special algorithm for rhodos B side and gizah B side, so the result may be under the evaluated for those 2 wonders.

## Summary of the observations
* The average number of points is around 50 regardless of the wonder.
* The average number of points of players winning the game is around 58.
* Cards
   * The optimum number of Brown card to win a game seems to be between 2 and 4 brown cards 
   * You can win a game without Grey cards (this is actually a good strategy)
   * Blue cards are good but not necessary to win the game.
   * Either don't go green or try to get at least 2 family or 5 card of the same kinds to increase your probability of winning.
   * Winning wars is critical (especially age 3) in a 3 players game if you want to win.
* Wonders
   * Wonders are not equivalent. 
   * olympia B, alexandria B, rhodos B have the highest probability to win
   * alexandria A, ephesos A and babylon A have the lowest.

## Number of points
One of the question I always asked myself while playing seven wonder, is what is a 'good' game. How many points should I do to consider the play as a good game, even if I'm not the winner.

### Average points
The table bellow shows the average number of points depending on the wonder of the player.

|  wonder | olympia B | babylon A | rhodos A | rhodos B | alexandria A | alexandria B | ephesos A | ephesos B | gizah A | gizah B |
|:-------:|:---------:|:---------:|:--------:|:--------:|:------------:|:------------:|:---------:|:---------:|:-------:|:-------:|
| average | 50        | 49        | 49       | 50       | 50           | 50           | 50        | 52        | 49      | 50      |
| min     | 17        | 20        | 23       | 16       | 25           | 24           | 19        | 19        | 22      | 19      |
| max     | 82        | 73        | 74       | 76       | 76           | 76           | 73        | 77        | 74      | 78      |
| STD Dev | 8.8       | 7.9       | 8.1      | 8.6      | 7.6          | 8.8          | 8.4       | 8.8       | 8.7     | 8.3     |

### Analysis
There is little difference between the wonders in terms of average points
* Minimum average points is 49 (babylon A, rhodos A, gizah A)
* Maximum average points is 52 (ephesos B)
* We had some very bad players (16 points). Remember that a user that would trash all cards would get 19 - 6 = 13 points. 
* We had some very good (or very lucky) players (82 points with olympia B). My own personal records is 66 points. Details of this particular game can be found bellow:

The standard deviation is between 7.6 (alexandira A) and 8.8 (alexandira B, ephesos B, olympia B).
* Except for gizah, the B side seems to always have a larger standard deviation than the A side. This would go into the direction that the skill of the players has more importance for B side than for A side.
* If we consider that the average number of point is 50, and the average standard deviation is around 8. 
   * It means that 68% of the players will do between 42 and 58 points. 
   * If you do 50 or more points you are an average player.
   * If you do 58 points or more you are in the top 16%, 
   * If you do 66 points of more you are in the top 2.5%

Best number of point in the simulation:

| wonder       | coins | wonder | blue | green | red | yellow | purple |
|--------------|-------|--------|------|-------|-----|--------|--------|
| ephesos B    | 9     | 10     | 2    | 38    | -5  | 0      | 0      |
| alexandria A | 1     | 10     | 24   | 1     | 5   | 3      | 7      |
| olympia B    | 4     | 11     | 29   | 0     | 18  | 3      | 17     |

## Number of points to win
Another question I often ask myself, is the number of points I should do to win a game. 

Looking at the data of the previous section is easy answer is: at least 50 points in order to be above the average. But we can use the simulation to get a better picture.

### Average winning points

The table bellow shows the number of points for the winner player

|  wonder | olympia B | babylon A | rhodos A | rhodos B | alexandria A | alexandria B | ephesos A | ephesos B | gizah A | gizah B |
|:-------:|:---------:|:---------:|:--------:|:--------:|:------------:|:------------:|:---------:|:---------:|:-------:|:-------:|
| average   | 58        | 56       | 56       | 57           | 56           | 58        | 57        | 60      | 57      | 57  |
| min       | 32        | 39       | 39       | 42           | 40           | 41        | 41        | 43      | 40      | 39  |
| STD Dev   | 6.8       | 6.0      | 6.3      | 6.1          | 6.1          | 6.3       | 6.3       | 6.7     | 6.6     | 6.4 |

### Analysis
Again we see that there are some small differences between the wonder (56 to 60 ) and that once again ephesos B is the one with the highest points.

We can also see that there is approximately a difference of 7-8 points between an average player and a winning player. Indeed as seen in the previous analysis, 58 points is a good game, and probably a winning game.

We can also see that some time a robot with with as little a 32 points (olympia B), but this is probably a game with very bad players. For the other wonders, a minimum number of 40 points was at least necessary to win a game. 

In order to understand the difference between the number of points when playing a game and the number of points to win a game, here are two graphs:
* The distribution of the number points realized by the different players. 
* The probability of winning according to the number of points realized.

[[images/hist_points_3players.png|height=220px]]
[[images/prob_points_3players.png|height=220px]]

* We are facing Gaussian distribution (after all we are using random robots weights)
* If all players have the same skills, then each one of them has a 33% probability of winning. This limits is indicated on the graph.
* We can see that we need at least 52 points to have an 'above average' probability to win the game. This confirm the finding in the "Number of points" analysis.

## Winning strategy
Another question I often ask myself, is what is 'the best' strategy to win the game. The answer is simple: adapt yourself. But can we use the simulation to learn a bit more about the winners ?

### Resources
Can you win a game without any resources? Is it better to have a lots of resources? or to buy from your neighbors?

First let's look at the distribution of brown cards belonging to a player at the end of the game.
  
[[images/hist_brown_3p.png|height=220px]]
[[images/prob_brown_3p.png|height=220px]]

* The robot never got more than 6 Brown cards (this is already a lot)
* Using 0 brown card do not prevent you to win, but this is highly unlikely.
* Using 5 or more brown card do not help.
* The optimum seems to be between 2 and 4 brown cards 
* Note that some wonder have an additional resource, this is not shown in this graph. So ideally the same analysis should be done depending on the wonder for instance. 

Then let's look at the distribution of grey cards belonging to a player at the end of the game.  

[[images/hist_grey_3p.png|height=220px]]
[[images/prob_grey_3p.png|height=220px]]

* The robot never got more than 3 Grey cards (logical)
* Not only is it possible to win a game without grey cards, but this is actually a good strategy.
* Getting 2 or more grey cards seems to reduce your probability of winning.

### Blue cards
Can you ignore blue cards and still win the game?

The graph bellow shown the number of points realized by blue cards, not the number of blue card.

[[images/hist_blue_3p.png|height=220px]]
[[images/prob_blue_3p.png|height=220px]]

* The distribution of point is a Gaussian with a mean around 20 points. Note that the Gaussian is very flat.
* There is no clear indication that blue cards are needed to win a game, except for the (not very probable case) where more than 30 points are realized with blue cards.
* Getting at least 5 points using blue cards, helps to win.
* There is a peak at 6, 8, 14/15, 18 and 23-25 that are better than the rest. I suppose this correspond to a certain combination of blue cards that are particularly benefit. If the 6, 8, 14/15 is easy to guess (who is 6 or 8 points?), the other peak should need a deeper analysis of the exact cards chosen to have a better explanation.

### Green cards
What about science? Is this a good or bad strategy? I don't like them so much because it can be very dangerous to play science, but I have win a few game using them.

The graph bellow shown the number of points realized by green cards. Due to the fact that not all values are possible, this makes it a be more difficult to read than the other graphs.

[[images/hist_green_3p.png|height=220px]]
[[images/prob_green_3p.png|height=220px]]

* Not playing green cards seems to be a good strategy, but playing a lots of green cards (25 points or more) also. So either don't go green, or go full speed on it.
* I was expecting peaks around 10 and 26 points, but actually the robots has tried all combination more or less with the same probability. 
* The following combinations have positive probability: 5 of the same kind (25 points), 2 family (26 point). Adding a card to 2 family is good, but if you want to add one more, then add the same type again to get five of the same kind. Note that 5 of the same kind is only possible using a purple or babylon. 

### Red cards
Red cards is always complicated, because it highly depends on your neighbors. Going into a war race is the best way to loose a game.

The graph bellow shown the number of points realized by red cards not the actually number of red cards purchased by the player.

[[images/hist_red_3p.png|height=220px]]
[[images/prob_red_3p.png|height=220px]]

* You can win without red cards, but this is quite unlikely (remember we are in a 3 players games)
* If you go to war, go and win age 2 and 3, both side. 15 or more war points is the strategy to follow to increase the probability of winning. The important part is to win the last ages (10 points) and possibly something before also. 
* Interestingly, not going to war seems to be so bad the in the special case of -1 points of war, the robot NEVER managed to win a game in this case.

### Yellow cards
As this study is only based on the number of points thanks to the card, the yellow card graph do not help us to understand the yellow cards of age 1 and 2 (as they do not give any victory points). Another simulation, keeping the actual cards used should be done for a better understanding of yellow cards.

Nevertheless here are the graph for points from yellow cards.

[[images/hist_yellow_3p.png|height=220px]]
[[images/prob_yellow_3p.png|height=220px]]

* Yellow card helps to win. The more point the better. Not having any points using yellow cards slightly reduce the odds of winnings.
* The peak at 3 points can probably be explained by the arena card.
* Using a yellow card for 1 or 2 points, is not a good idea.

### Purple cards
Purple cards are easy, if they bring points, buy them. The difficulties is that you need to know them, in order to make sure to have enough resources to be able to build them. In that regards, the robot has the big advantage of noting it all, so he can plan its resource to build Guilds that will be advantageous. 

[[images/hist_purple_3p.png|height=220px]]
[[images/prob_purple_3p.png|height=220px]]

* The more points you do with purple cards, the better.
* The Gaussian distribution (ignoring the peak at zero) shows that you are probably going to get some purple cards, and that you are probably going to get 6-8 points out of them. 
* The other alternative is that you don't get any purple, and this do not help you to win.

### Coins
What about coins, are they useful to win the game or not? 

The graph bellow shown the number of points realized by coins at the end of the game.

[[images/hist_coins_3p.png|height=220px]]
[[images/prob_coins_3p.png|height=220px]]

* Ending the game with some coins seems to help to win. Or putting in another way, player that have coins at the end of the game, have a higher probability to win.
* Between 9 to 15 coins at the end of the game (3 to 5 points from coins) is a good indication that the game went well for the player. Having a lots of coins, do not change much after this. 
* The distribution of the points done using coins, has a peak around one, but then decrease, so it is not trivial to get 3 to 5 points using coins.

## Wonders
What about the wonders? are the all equivalent? I always feel that some wonder are more difficult to play than others, more challenging. Is this a human feeling or does the AI has the same issue.

|  wonder | olympia B | babylon A | rhodos A | rhodos B | alexandria A | alexandria B | ephesos A | ephesos B | gizah A | gizah B |
|:-------:|:---------:|:---------:|:--------:|:--------:|:------------:|:------------:|:---------:|:---------:|:-------:|:-------:|
| win | 41%       | 28%       | 27%      | 39%      | 23%          | 41%          | 25%       | 35%       | 38%     | 35%     |

As we are in a 3 players game, if all wonders were equivalent, they would all have a probability of 33% to win the game. This is obviously not the case. 
* This may indicates that some wonder are easier to win with, it may also indicate that the AI do not know how to play some of the wonders. This however probably indicated how a beginner user will feel when facing the wonders.
* The easier to win with are olympia B, alexandria B, rhodos B and gizah A
* The most difficult to win with is alexandria A, ephesos A and babylon A
* It is interesting to note that except for the case of gizah, the B side seems to be always easier to win with.
* The difference can be quite spectacular. Alexandria B side has nearly twice a much chance to win than the A side. This can be explained that getting free resource only at age 2 is much less valuable than the additional 3 victory points of the A side. Especially in a 3 players games where resources are quite sparse. 

A details comparison of which wonder win when playing against each other can be found bellow. The table can be read the following way: If the number if above 50%, then then wonder of the row, has a higher probability of winning than the wonder of the column when playing in the same game.

When olympia B is playing against babylon A, its player has an additional probability of 16% of winning the game. 

| looser    winner | olympia B | babylon A | rhodos A | rhodos B | alexandria A | alexandria B | ephesos A | ephesos B | gizah A | gizah B |
|:-----------------------:|:---------:|:---------:|:--------:|:--------:|:------------:|:------------:|:---------:|:---------:|:-------:|:-------:|
|        olympia B        |           |    66%    |    59%   |    51%   |      67%     |      49%     |    66%    |    52%    |   54%   |   55%   |
|        babylon A        |    34%    |           |    55%   |    35%   |      57%     |      37%     |    56%    |    43%    |   36%   |   51%   |
|         rhodos A        |    41%    |    45%    |          |          |      51%     |      38%     |    47%    |    50%    |   38%   |   33%   |
|         rhodos B        |    49%    |    65%    |          |          |      68%     |      46%     |    67%    |    55%    |   48%   |   53%   |
|       alexandria A      |    33%    |    43%    |    49%   |    32%   |              |              |    44%    |    36%    |   23%   |   34%   |
|       alexandria B      |    51%    |    63%    |    62%   |    54%   |              |              |    69%    |    55%    |   57%   |   57%   |
|        ephesos A        |    34%    |    44%    |    53%   |    33%   |      56%     |      31%     |           |           |   38%   |   42%   |
|        ephesos B        |    48%    |    57%    |    50%   |    45%   |      64%     |      45%     |           |           |   56%   |   57%   |
|         gizah A         |    46%    |    64%    |    62%   |    52%   |      77%     |      43%     |    62%    |    44%    |         |         |
|         gizah B         |    45%    |    49%    |    67%   |    47%   |      66%     |      43%     |    58%    |    43%    |         |         |

* If you are playing alexandria A in a game against gizah A and rhodos_B, you will have to be a very good player to be able to win the game. 