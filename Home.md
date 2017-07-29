## Brainstorming

### Tech stack

* C
* SDL
* TBD: Audio framework.
* Tile-based
  - No sub-tile entities, at least for Ludum Dare.
* Needs ray tracing for determining if something is in a camera's line of sight.
  - Will not handle reflections.
* Needs ray tracing for determining if the laser points at the camera.
  - Can be vastly simplified, since we just need to check one path from the laser, through any reflections (at predetermined angles), until it hits an obstruction, then check if that obstruction is the camera.

### Mechanics

* Power meter
  - Goes down continuously at a fixed rate.
  - Goes down by a fixed amount each time you go through a door.
  - Goes up when you get a battery.
    - TBD: Are all batteries equivalent? Probably yes at least for Ludum Dare.
* Movement
  - Grid based, North/South/East/West.
  - Default keys: <kbd>W</kbd><kbd>S</kbd><kbd>A</kbd><kbd>D</kbd>.
* Pushing
  - You can push movable objects by walking towards them while already touching and facing them.
* Interactions
  - You can interact with objects by pressing a certain key.
  - Default key: <kbd>E</kbd>.
  - Pick up/carry/put down.
    - If an object can be picked up, and your hands are empty, interacting with it will be picked up.
    - If you're holding an object, pressing the interact key will put it down.
    - You can be seen while carrying an object, even if the object would otherwise hide you. Rationale: The camera can see your feet. (Look, it's 2D, let's keep it simple.)
  - Interacting with a door opens it, and uses power &mdash; but less than a battery provides.
* Laser
   - Useful for destroying cameras.
   - Can reflect off certain things.
   - Attribute: powered. True or false.
* Objects
  - Attribute: reflectance. How reflective it is.
    - For future flexibility, I'm going to make it assume that it can have multiple levels of reflective-ness, but only care if `reflectiveness > 0` for Ludum Dare.
  - Attribute: movable. Whether or not it can be picked up.
  - Attribute: pushable. Whether or not it can be pushed.

### Win conditions

You win if you go through the final door before you run out of power.

Yay, you saved the robot!

### Lose conditions

You lose if any of the following happens:

* You are within a camera's line of sight (determined via raytracing).
* You run out of power.