# First Things First, Let's Make The Game Run: 

1.  Display the board's grid 
2.  Read arrow keys for coordinate selection
3.  Read the return / space bar for toggling color
4.  Track which squares are filled vs empty
6.  Display "Victory!" when all cells are filled
7.  Exit!  

# And After That, Let's Flesh Out First Drafts: 

1. Storing data for the game
2. Rendering via curses
3. Movement and selection
3. Game end condition checking

# Random Thoughts: 

* Paint should dry after a set number of turns. 
* To cue the player that the cell is about to dry, have it flash a few loops before it finalizes



# Guidelines  

* Strive to keep visualization separate from game mechanics 



# The Board

* Board contains the logical information about the game state
* Configurable rows and columns of coordinates 



# Curses Renderer 

* Renders the board 
* Can change color 
* Displays 2 types of squares: empty, filled