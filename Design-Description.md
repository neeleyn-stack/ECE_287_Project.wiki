# Project Standards

## Cards
Each card is assigned a 6 bit value. These values can be found in Reference.txt or [here](https://github.com/neeleyn-stack/ECE_287_Project/wiki/Card-Numbers). 

## Columns
We used a 90 bit bus for each column that would be able to hold up to 15 individual cards. The columns are populated at the start of the game by the shuffle.v and deal.v modules. These columns are also passed to the user input and visual display modules, and are updated over the course of game.

The bottom card of the column is represented by the first 6 bits of the bus, then the second card is represented by the next 6 bits, and so on. Any slot of the column that is empty is populated with 0s that represent no card.

## Hold Slots
Each hold slot is a 6 bit register that can store a single card.

## Color Indicators
We used a single bit wire for each suit's face removal button. When the indicator is equal to 1, all conditions have been met to remove the cards from play and place them face down in a hold slot.

# Modules
## ECE_287_Project.v
This module is the driver for the problem. It initializes necessary variables, takes player input and instantiates the other modules. When the start button is pressed by the player, it times the players input to determine how much the deck should be shuffled.

## shuffle.v
This module retrieves the deck from deck.mif, then switches the top card of the deck and a randomly selected card repeatedly while the start button is being held down. The deck is a 240 bit register. The module uses the lfsr.v module to get random numbers between 0 and 39, and determine if they're valid. If a number isn't a valid part of the deck, the swap is not made.

## lfsr.v
The LFSR module generates random numbers between 0 and 39, corresponding to the size of the deck. Whenever the module generates a 6 bit number that is greater than 39, it marks the number as invalid.

## deal.v
This module splits the shuffled deck from shuffle.v into 8 different 90 bit busses to represent each column. Each column contains 5 cards, which occupy the first 30 bits of the bus.

## completeFace.v
This module scans the columns and hold slots for face cards, then sets the color's indicator to 1 if 4 face cards of the same color are on top of their columns or in the hold slot and outputs an 11 bit mask. 

It does this by searching all columns for their highest non-zero card, then checking if that card is a green, black, or red face card. It also checks each column for face cards of each color. When the search finds a face card, it adds to a count of that color's face card, then adds the column or hold slot that the card is located at into a mask. If the count is 4, the indicator for that color equals 1.

The indicators and masks are outputs.

The mask has the following layout: [0-7] = col0-7, [8] = hold0, [9] = hold1, [10] = hold2

## removeFace.v
When the user presses the remove face button and all 4 face cards of a color are on top of their columns (found using completeFace.v), the face cards of the chosen color are removed from the game and placed face down in a hold slot.

This module functions by making a copy of the current board. If the color's indicator = 1, and the player's input = 1, it then uses the face card mask to find the face cards and remove them from the columns. Once the cards have been successfully removed, a face down card is placed in the leftmost empty hold slot. The module then outputs the updated board.

## vga_cards.v


## user_input.v


## game_switches.v
This module is a debouncer for the switches. Each switch has to go through two flip-flops for stability. In addition it sends the output of the switches, which means shuffling/ dealing the deck, and collecting the facer cards.

## vga_test.v
This module is to test if the vga is working by displaying several multicolored rectangles on it. It is unused unless set as the top level module instead of ECE_287_Project.v. 
