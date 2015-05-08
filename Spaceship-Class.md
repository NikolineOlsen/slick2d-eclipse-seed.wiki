## Spaceship

In order to create a spaceship that could both be constricted by barriers and lose life if it did something it shouldn't do, the different classes were called in the spaceship class. Some of those include: Collision detection on the spaceship, health, speed and fuel for the spaceship as well as the movement of the spaceship. 

With the help of the collision detection on the spaceship and other objects in the game, the spaceship could lose life whenever it collides with the platform with too much of an angle. 

The speed of the spaceship is also increased over time when the up-arriow key is held down. This brings us to the movement part of the spaceship: 

The movement of the spaceship is created by adding a force to the spaceship in the direction of the arrow key that is pressed. The spaceship is set to move in all directions, when the arrow keys are pressed as well as the WASD-keys. Different things change when the arrow keys are pressed, for example whenever the UP-key is pressed, it will accelerate, as well as use a little bit of fuel for ever second the UP-key is pressed. 
Whenever the LEFT- or RIGHT-arrow-keys are pressed the ship will rotate to the direction it the keys are pressed also. So another important factor of the spaceship is the angle variable that keeps track of the angle of the spaceship image at all time. So when the angle is right (inbetween -100 and -70 degrees), and it collides with the platform it will refuel. 

The spaceship can also keep a score, and it will get some points every time it refuels the ship. 