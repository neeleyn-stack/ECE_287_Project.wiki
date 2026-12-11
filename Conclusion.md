# Overview
This project is an FPGA port of the game "Shenzhen Solitaire". It is designed to run on the Cyclone V 5CSEMA5F31C6. The game was programmed using Verilog on Quartus Prime. There are 40 cards, each of which is assigned a numerical value to be represented as a 6 bit integer that can be moved around registers. There are 8 columns, 3 hold slots, a rose slot, and 3 suit slots, all of which are busses designed to hold a specific number of cards.

# Gameplay Results
As far as we've tested, the game doesn't have any bugs that the player would encounter over the course of a game. The deck is shuffled randomly so many times that it's incredibly unlikely for a player to run into the same board twice. The game gives visual indication for when the player has selected a card and can make a move. Overall, this is a good first draft of the game in our opinion, but can be iterated on to improve quality of life and gameplay feel substantially.

# Potential Improvements
## Improved Controls
The biggest gameplay improvement that could be made is adding a button to navigate the cursor to the left, rather than just the right. The current version was made without the knowledge of the additional 3 KEY buttons on the FPGA, which the reset button could be moved to.

## Face Card Indicators
The indicators for when the face cards can be removed from the game do not light up in our current version, so players must check manually to see if they have all face cards exposed. This could be done using the pre-existing face card indicator wires.

## Victory Screen
The game could detect when all of the win conditions have been met and show a victory screen. The easiest way to implement this would be to check that all 8 of the main columns are empty, as the only way to achieve this is to complete all win conditions.


