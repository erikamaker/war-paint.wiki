# Make The Game Run

1.  Display the board's grid 
2.  Read arrow keys for coordinate selection
3.  Read the space bar for toggling color
4.  Track which squares are filled vs empty
6.  Display "Game Over!" when all cells are filled
7.  Exit!  


# Make The Game More Interesting

1. Add a class to represent the non-player CPU 
2. Extend board data to include which player marks the cell
   - E.G. rather than @painted being boolean, @painted could be assigned a state of :player or :cpu 
3. Have loop task player for their move first, then CPU for theirs. 
4. For now, we'll have the CPU pick the first non-blue cell it finds. 





# Random Thoughts: 

* Stop clock ? 


# Guidelines  

* Strive to keep visualization separate from game mechanics 



# The Board

* Board contains the logical information about the game state
* Configurable rows and columns of coordinates 



# Curses Renderer 

* Renders the board 
* Can change color 
* Displays 2 types of squares: empty, filled