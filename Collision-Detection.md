## Collision Detection

The Collision Detection class is used to create some barriers around the objects in the game. This enables us to create consequences whenever two barriers collide with each other. 

We started by creating 3 different types of collision detectors. One for the planet, one for the spaceship and one for the platforms. The platforms were the landing platforms situated on top of the planets, where the spaceship should land on. 

The collision detection on the spaceship enables it to detect whenever the spaceship alone collides with any other collision detectors. The spaceship collision ables to detect whenever the spaceship should and should not lose life, or hinder its movement when it's trying to cross the bounderies. 

Having a collision detection on the planets , creates the illution that the spaceship cannot just pass right through the planet. The collision on the planet therefore stops the spaceship from crossing that barrier. 

The collision on the platform was a bit more tricky, as the main point of the lander game is to land a spaceship slowly and precisely on a platform otherwise it would lose life.  The collision detection on the platform should therefore detect whether or not the spaceship lands and whether the angle is a tiny bit off. If the angle would be wrong, when colliding with the planet, the spaceship should loose life. 




