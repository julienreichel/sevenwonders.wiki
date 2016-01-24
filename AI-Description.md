This page describe the Artificial Intelligence (AI) developed for playing the Seven Wonder board game.

## Principles:

An initial AI was build based on the following principles:
* The AI gets it card like a normal player
* The AI compute a value of each cards
* The AI compute the value of the current wonder stage
* The AI choose the card to play (or to build a wonder stage) according to the value of the card.
* The AI choose randomly cards to be discarded or used to build the wonder.

## Card value

The AI computed the value of a card the following way
* Immediate point value of the cards
  * For Blue card this is the point of the card
  * For Green card, this is the additional number of point brought by the card
  * For Yellow and Purple card, this is the number of point brought by the card at the moment of play
* War points or the card
  * This is difference in the number of war points thanks to this new card, if the military point where counted at the end of this turn
* Coins given by the card
  * The number of coins is divided by 3 as 3 coins is equivalent to one victory points.
* The cost of the card
  * This is a negative value. The number of coins needed are divided by 3.
* The usefulness of the card for the future
  * This is the most complicated value to compute, it is based on 2 principles:
    * What card could be bought if we have this card and that are not accessible if we do not have it
    * What additional value would get card that we do not own yet (but that we may get in the future) if we have this card.
  1. For all cards not yet played, we look at the card value. If the card is not accessible with our current resource the card value is zero.
  1. We do the same exercise assuming that we now own the card to be evaluated
  1. The difference between the two is divided by 2 (because we need 2 cards to get this value) and divided by the number of player (because we are not sure to get the card). For the Guild, all guilds are assumed to be potentially available at this point. 
  1. The usefulness of the card is computed as the sum of all value of potential future cards.
* The usefulness of the card to build the wonder
   * First we check if this card allows us to buy the wonder for a cheaper price than without. If yes, then the number of reduced coins (divided y 3) give the value of the card.
   * If it is currently not possible to build the wonder stage, and that this card makes it possible, the value of the card is half of the value of the wonder stage (because we will need another card for the wonder).
   * If the card do not make it possible to build the wonder, but is needed, then the value of the card is computed as the value of the wonder stage divided by 3 (as we will need at least 2 other cards).
   * The value of each stage of the wonder is actually increased to take into account the fact that building the first stage is necessary for the following ones.

The final value of the card is computed using the sum of all individual value, multiplied by a random weights between 0 and 4. This random weights have 2 purposes:

1. Make is less easy to predict to robot behavior
1. Introduce place for optimization and training of the robot. 

## Wonder value

The AI compute the value of building a wonder the following way:
* The value of the wonder are set to 3, 5 and 7 regardless of the actual gain given by the wonder stage (except for gizah B, where 3, 5, 5, 7 is used)
* The target is to build one wonder per age.
   * If this is the current age for this wonder, the value is divided by the number of card left to play. This way the robots do not overprice the build of a wonder in the early stage of the hands.
   * The the wonder has not been build in the previous age, then its value is increased each time a card is played
   * The value of the wonder for next stage is divided by 6.

## Strength of the AI

Using full random weight for the card value leads to AI that behave like a real human population. 
Some robots are good (even very good) player, but most of them are average to beginner players.
This means that a human with a little bit of experience will be able to win against the robot in most cases (especially for 3 or 4 players games)

