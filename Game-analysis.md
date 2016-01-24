This page describe some of the findings and observation make after letting a random population of robot players play against each other.

Note: Many of the observation of this page are probably valid also for 'Human' players, however it is difficult to guess if the fact of using robot players is introducing bias in the results. 

## Summary of the test conditions.
* 3 players game
* More than 3500 games were played by the robots
* Each time a new game is started, an new robot is created. This means that we are looking at a very heterogeneous population of players. Including very bad players.
* The robot do not know how to play the following wonders so they are not present in those results: halikarnassus (A and B side), olympia A side, babylon B side.
* The robot had no special algorithm for rhodos B side and gizah B side, so the result may be under the evaluated for those 2 wonders.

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

Some notes about min and max points
* We had some very bad players (16 points). Remember that a user that would trash all cards would get 19 - 6 = 13 points. 
* We had some very good (or very lucky) players (82 points with olympia A). My own personal records is 66 points. Details of this particular game:

| wonder       | coins | wonder | blue | green | red | yellow | purple |
|--------------|-------|--------|------|-------|-----|--------|--------|
| ephesos B    | 9     | 10     | 2    | 38    | -5  | 0      | 0      |
| alexandria A | 1     | 10     | 24   | 1     | 5   | 3      | 7      |
| olympia B    | 4     | 11     | 29   | 0     | 18  | 3      | 17     |

The standard deviation is is between 7.6 (alexandira A) and 8.8 (alexandira B, ephesos B, olympia B).
* Except for gizah, the B side seems to always have a larger standard deviation than the A side. This would og into the direction that the skill of the players has more importance for B side than for A side.
* If we consider that the average number of point is 50, and the average standard deviation is around 8. 
   * It means that 68% of the players will do between 42 and 58 points. 
   * If you do 50 or more points you are an average player.
   * If you do 58 points or more you are in the top 16%, 
   * If you do 66 points of more you are in the top 2.5%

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
