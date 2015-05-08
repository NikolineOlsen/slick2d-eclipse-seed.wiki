# Parallaxing

To create 3D depth illusion in the game a parallaxing effect is coded into the game. 
This is done in the main class "Lander", by translating each game layer with different multipliers depending on their order on the screen. By multiplying the background layers with a smaller multiplier, and the foreground layers with a higher multiplier, the depth illusion is made. 