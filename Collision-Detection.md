## Collision Detection

The Collision Detection class is used to create some barriers around the objects in the game. This enables us to create consequences whenever two barriers collide with each other. 

We started by creating 3 different types of collision detectors. One for the planet, one for the spaceship and one for the platforms. The platforms were the landing platforms situated on top of the planets, where the spaceship should land on. 

The collision detection on the spaceship enables it to detect whenever the spaceship alone collides with any other collision detectors. The spaceship collision enables the game to detect whenever the spaceship should and should not lose life, or hinder its movement when it's trying to cross the boundaries. 

Having a collision detection on the planets , creates the illusion that the spaceship cannot just pass right through the planet. The collision on the planet therefore stops the spaceship from crossing that barrier. 

The collision on the platform was a bit more tricky, as the main point of the lander game is to land a spaceship slowly and precisely on a platform otherwise it would lose life.  The collision detection on the platform  therefore detects whether or not the spaceship lands and whether the angle is a tiny bit off. If the angle is wrong, when colliding with the planet, the spaceship looses life. 

This class is only used to output boolean variables for whether the spaceship collides with planets or platforms, all logic concerning what to do when colliding is done in the spaceship class. 

The class also includes collision for the gravitational fields around the planet, to check if the player should be affected by which planet it is close to. 




