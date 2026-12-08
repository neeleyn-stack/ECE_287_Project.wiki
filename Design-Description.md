

# Modules
## ECE_287_Project.v
This module is the driver for the problem. It initializes necessary variables, takes player input and instantiates the other modules. When the start button is pressed by the player, it times the players input to determine how much the deck should be shuffled.

## shuffle.v
This module switches the top card of the deck and a randomly selected card a number of times determined in the driver to shuffle the deck. The deck is a 240 bit bus, where the lowest index is the top of the deck.

## lfsr.v
The LFSR module generates random numbers between 0 and 39, corresponding to the size of the deck. The module does not use a seed, as a variable number of swaps allows for more possible permutations.

## deal.v
This module splits the shuffled deck from shuffle.v into 8 different 90 bit busses to represent each column. Each column contains 5 cards, which occupy the first 30 bits of the bus.

## completeFace.v
This module scans the columns and hold slots for face cards, then sets the color's indicator to 1 if 4 face cards of the same color are on top of their columns or in the hold slot.

## removeFace.v
When the user presses the remove face button and all 4 face cards of a color are on top of their columns (found using completeFace.v), the face cards of the chosen color are removed from the game and placed face down in a hold slot.

# The Deck and Cards
## Card identities
Each card is assigned a 6 bit value. These values can be found in Reference.txt or [here](https://github.com/neeleyn-stack/ECE_287_Project/wiki/Card-Numbers)