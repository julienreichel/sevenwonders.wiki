This page describe some of the findings and observation make after letting a random population of AI players play against each other Seven Wonder.

Note: Many of the observation of this page are probably valid also for 'Human' players, however it is difficult to guess if the fact of using AI players is introducing bias in the results. 

## Summary of the test conditions.
* 1000 games were played by the AI for each combination of players (1000 games with 3 players, 1000 games for 4 players,...)
* The AI players where selected before the simulation is started. Every 250 games, 1/3 of the players is changed (the ones loosing more than the other) and are replaced by new players. Most of the players are quite good players.
* The AI is able to play all wonders.

## Summary of the observations
* There are some differences between the wonders. 
* Halikarnassus B is much better than halikarnassus A side, and it gets better when the number of players in the game increase.
* Olympia B side and Rhodos B side are good wonder when playing a small number of player games.

## Winning probability
The table bellow shows the percentage of times a player with the given wonder is winning the games. To understand the table bellow, one should remember that for 3 players games, in average a wonder should win 33% of the time. In a 5 players games the same wonder will win only 20% of the time. Number in **bold** indicates percentage above the average winning probability.

|                 | 3 Players | 4 Players | 5 Players | 6 Players | 7 Players |
|-----------------|:---------:|:---------:|:---------:|:---------:|:---------:|
| babylon A       |     19    |     16    |     11    |     7     |     7     |
| halikarnassus A |     14    |     17    |     8     |     12    |     9     |
| alexandria A    |     27    |     18    |     15    |     10    |     10    |
| olympia A       |     33    |     22    |     18    |     10    |     10    |
| ephesos A       |     27    |     18    |     17    |   **17**  |     11    |
| babylon B       |     29    |   **26**  |     18    |     13    |     12    |
| rhodos A        |     32    |     23    |   **21**  |   **17**  |     13    |
| olympia B       |   **44**  |   **29**  |     20    |   **20**  |   **15**  |
| gizah A         |   **40**  |   **30**  |   **23**  |   **19**  |   **16**  |
| rhodos B        |   **47**  |   **32**  |   **24**  |   **17**  |   **16**  |
| alexandria B    |   **42**  |   **28**  |   **22**  |   **20**  |   **18**  |
| gizah B         |   **37**  |   **28**  |   **25**  |   **23**  |   **18**  |
| ephesos B       |   **40**  |   **31**  |   **28**  |   **24**  |   **19**  |
| halikarnassus B |   **36**  |   **31**  |   **29**  |   **25**  |   **24**  |

### Analysis
* B side wonders have a higher probability of winning than A sides for most wonders. 
 * The exception is Gizah, whose A side is slightly better in case of small (3, to 5) number of players.
 * Halikarnassus is the wonder where the A and B sides makes the most difference.
* Halikarnassus B side probability highly increase with the number of players in the, it goes from slightly better than average in a 3 players game, to much better than average (24% instead of the average 14% in 7 players game). This is quite logical as more player, means more cards in the discard pile.
* Olympia B side and Rhodos B side probabilities decrease with the number of players in the game. 
 * For Rodhos this can probably be explained by the fact that winning wars is very important small number of players games (because you get point for winning and the other do not get any points).
 * For Olympia, this can probably be explained by the fact that the last wonder is highly dependent on the purple card chosen by the neighbors, and the in large player games, the probability that your neighbors do not get any purple card is quite high. 
* Babylon is by far the most difficult wonder. Note that this might be caused by the way the AI treats green cards. If Babylon A side plays against Halikarnassus B side then it has 3 times less change of winning the game than its opponent in a 7 players games.

### Average number of points

The table bellow shows the number of points for each wonder.

|                 | 3 Players | 4 Players | 5 Players | 6 Players | 7 Players |
|-----------------|-----------|-----------|-----------|-----------|-----------|
| babylon A       | 47.5      | 46.7      | 47.3      | 48.1      | 45.9      |
| halikarnassus A | 46.3      | 47.3      | 47.5      | 48.5      | 48.5      |
| babylon B       | 51.0      | 49.0      | 49.4      | 49.7      | 48.7      |
| alexandria A    | 49.7      | 47.5      | 49.5      | 49.0      | 48.7      |
| olympia A       | 50.1      | 47.9      | 50.1      | 49.7      | 49.1      |
| ephesos A       | 51.1      | 48.4      | 49.7      | 51.0      | 49.4      |
| rhodos A        | 49.1      | 48.6      | 50.3      | 51.2      | 49.8      |
| **Average**     | 51.1      | 49.3      | 50.7      | 51.0      | 50.2      |
| gizah A         | 52.5      | 50.0      | 51.6      | 52.2      | 51.1      |
| rhodos B        | 52.1      | 50.2      | 51.9      | 51.8      | 51.1      |
| olympia B       | 53.2      | 49.6      | 51.6      | 52.3      | 51.3      |
| gizah B         | 52.7      | 49.9      | 52.1      | 52.2      | 51.7      |
| alexandria B    | 52.9      | 50.6      | 51.8      | 51.6      | 51.8      |
| ephesos B       | 54.9      | 52.1      | 53.1      | 53.6      | 52.3      |
| halikarnassus B | 51.9      | 51.1      | 53.3      | 53.1      | 53.4      |

### Analysis
* There is a correlation between the average number of points done with a wonder and its winning probability. But the wonder making the highest average number of points in not necessary the one with the highest probability of winning. 
* Ephesos B side is most of the time the wonder making the highest average number of points. 
* There is up to 8 points difference between the best wonder and the worst one. This is a lot.
* Comparing this table with the initial test for 3 players shown in [Game analysis (3 players)], we can see that the difference between the wonders is higher in this experiments. 
  * This can be explained that we are now using trained players and thus the results are less random. For most wonder the average number of points has been increased. This tends to show that indeed this experiments is done with 'better' players than the random ones used in the previous test.
  * The only exception is Babylon A side, which can lead to the observation that the AI do not know well how to play this specific wonder. Also remember that the standard deviation was 7.9, meaning that the difference is not really significant. 

In addition to the average number of points made by each wonder, the graphs bellow shows the distribution of the points for 3 wonders for the 3 and the 7 players scenario. 

[[images/hist_points_3p.png|height=250px]]
[[images/hist_points_7p.png|height=250px]]

* The distribution is not exactly Gaussian, but this is probably caused by the number of sample (1000 games) being too low. 
* It is however clear that there is a difference between the various distributions.