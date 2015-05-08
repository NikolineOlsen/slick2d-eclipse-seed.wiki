# Graphical User inteface

The GUI class of Landergame is used to draw graphical information to the game screen. GUI content changes depending on player input and the states of the game. Making use of the Slick2D library methods for drawing graphical content, it renders textboxes explaining the game.

The class also checks for certain conditions. In the beginning of the game a introductory tutorial message is displayed, explaining how to play the game. If the player spaceship looses all health or fuel, a "loss screen" is rendered telling the player that he has lost. 

The class also handles certain player input. As is also explained in the informational GUI text when losing or entering the game, the player can press "R" for restarting the game, or "E" for exiting the game.

