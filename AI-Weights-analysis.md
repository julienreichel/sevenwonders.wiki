As described in [[AI Description]], one of the key factor of the AI, are the weights use to accumulate the 7 different values of the cards: 'military', 'points', 'coins', 'cost', 'cards, 'wonder', 'build'

The initial questions to answers are:
* Are the weight making and changes? Do we really have a difference between players ?
* What is to good range for the weights?

To test this the following simulation was run:
* 3 Player games
* More that 3600 games where played
* Random value between 0 and 4 was used for all the weights.
* At the end of the simulation we compare the distribution of the weights for all the AI and the distribution of the weight for the AI that have win a game. 

## Simulation result 

### Military weight
[[images/hist_w_military_3p.png|height=200px]]
[[images/prob_w_military_3p.png|height=200px]]

The weight should be larger than 1.5. The the influence seems to be uniform above this value. This seems to show that militarry is indeed important as shown in [[Game-analysis-(3-players)]].

### Direct points weight
[[images/hist_w_points_3p.png|height=200px]]
[[images/prob_w_points_3p.png|height=200px]]

The weight should not between 0.25 and 2 approximately. Interestingly, this means that the AI should not put too much interest on immediate gain.

### Coins gain weight
An additional moving average filter has been added to the second graph in order to have a less chaotique behavior of the curve to be able to draw some basic conclusions.

[[images/prob_w_coins_3p.png|height=200px]]

Optimal range seems to be above 1, even maybe above 2.5. 

### Buying cost weight
An additional moving average filter has been added to the second graph in order to have a less chaotique behavior of the curve to be able to draw some basic conclusions.

[[images/prob_w_cost_3p.png|height=200px]]

Optimal range seems to be above 1.5, even maybe above 2. 

### Usefulness for future cards weight
An additional moving average filter has been added to the second graph in order to have a less chaotique behavior of the curve to be able to draw some basic conclusions.

[[images/prob_w_cards_3p.png|height=200px]]

Optimal range seems to be between 0.5 and 3.

### Cards needed to build the wonder weight
[[images/hist_w_wonder_3p.png|height=200px]]
[[images/prob_w_wonder_3p.png|height=200px]]

The weight should be above 1. Then all value seems to be equivalent after this point.

### Building wonder weight
An additional moving average filter has been added to the second graph in order to have a less chaotique behavior of the curve to be able to draw some basic conclusions.

[[images/prob_w_build_3p.png|height=200px]]

Optimal range seems to be between 0.5 and 2.5.
