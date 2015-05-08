The gravitational effect made in this game stretches over these classes: CollisionDetection, Spaceship, Planet.

In this first part we look in the CollisionDetection class:

First we create three Booleans called: GravitationalEffect, GravitationalEffect2, GravitationalEffect3
These Booleans will be used to tell the player class whether it is close enough to the planet to be affect by it. There are three because we currently have three planets. This is the case everytime there is either 2 and 3 at the end of names.

Then we create three circles in CollisionDetection called: GPull, GPull2 and GPull3. These are the circles within which the gravity will be affecting the ship. These are set to be located in the center of each planet and with a radius relating  to the width of the planet image. This is simply because it seems like an appropriate size.

Once the GPull-Circles have been made we can check whether the shipCollider intersects with the GPull of a planet at which point the GravitationalEffect for the respective planet is turned to true.

Now we look at the planet class

In the planet class we create 2 variables: gx and gy. These 2 variables constitutes the x and y values that the spaceship will be dragged towards when affected by the gravity. Here we take players x and y position and subtract that from the planets x and y position. This will provide a vector which points towards the planet.

Now we look at the spaceship class

Here we have 3 if-statements that each GravitationalEffect variable that check if the player is within the gravitational zone of one of the planets. If a GravitationalEffect is true, gx and gy of that particular planet will be added to the other movement. If no GravitationalEffect is true no gx and gy will be added and the ship will continue without being affected by gravity.

One major problem with this system is that as the ship approaches the surface, the gravity decreases. Another obvious problem is that for every planet, gravity has to be implemented manually. A better way to implement it would be to create a function that automatically creates the gravitational field every time a planet is spawned, however we could not get that to work properly.



