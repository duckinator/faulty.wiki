## Brainstorming

Brainstorming for my [Ludum Dare 39](https://ldjam.com/events/ludum-dare/39) entry.

### General gameplay

oh no poor robot has to get out of an \~evil lab~ and their battery keeps running out.

what will they ever do?

run around and pick up batteries on the way out, of course.

also, if your battery runs out, you die.

(there's more backstory but NO SPOILERS)

### Tech stack

* C
* SDL
* TBD: Audio framework.

### Mechanics

* Power meter
  - Goes down continuously at a fixed rate.
  - Goes down by a fixed amount each time you go through a door.
  - Goes up when you get a battery.
    - TBD: Are all batteries equivalent? Probably yes at least for Ludum Dare.
* Movement
  - Grid based, North/South/East/West.
  - Default keys: <kbd>W</kbd><kbd>S</kbd><kbd>D</kbd><kbd>A</kbd>.
* Pushing
  - You can push movable blocks by walking towards them when you are adjacent to them and facing them.
* Interactions
  - You can interact with objects by pressing a certain key.
  - Default key: <kbd>E</kbd>.
  - Pick up/carry/put down.
    - If an object can be picked up, and your hands are empty, interacting with it will be picked up.
    - If you're holding an object, and pressing the interact key:
      - If you are facing and adjacent to an object, it will attempt to use the object you're holding on the object you're facing.
      - Otherwise, it will put down the object you're holding.
    - You can be seen while carrying an object, even if the object would otherwise hide you. Rationale: The camera can see your feet. (This assumption allows us to not have to reason about the height dimension.)
  - Interacting with a door opens it, and uses power &mdash; but less power than a battery provides.
* Laser
   - Useful for destroying cameras.
   - Can reflect off certain things.

#### Implementation details

* Objects
  - Attribute: `reflectance`, 0-100 (uint8_t). How reflective it is.
    - For future flexibility, I'm going to make it have multiple levels of reflectance, but only care if `reflectance > 0` for Ludum Dare.
  - Attribute: `can_move`, boolean. Whether or not it can be picked up.
  - Attribute: `can_push`, boolean. Whether or not it can be pushed.
  - Attribute: `can_carry`, boolean. Whether or not it can be carried.
    - Mutually exclusive with `can_interact`.
  - Attribute: `can_interact`, boolean. Whether or not it can be interacted with.
    - Mutually exclusive with `can_carry`.
* Laser
  - Attribute: `powered`, boolean. Whether or not it's on.
* Tile-based
  - Two types: Blocks, Items.
  - No blocks smaller than a tile, at least for Ludum Dare.
  - All items can be picked up and carried. Items _may_ have other functions when you interact with other objects while holding them.
* Needs ray tracing for determining if something is in a camera's direct line of sight.
  - Will not handle reflections.
* Needs ray tracing for determining if the laser points at the camera.
  - Can be vastly simplified, since we just need to check one path from the laser, through any reflections (at predetermined angles), until it hits an obstruction, then check if that obstruction is the camera.

### Win conditions

You win if you go through the final door before you run out of power.

Yay, you saved the robot!

### Lose conditions

You lose if any of the following happens:

* You are within a camera's line of sight (determined via raytracing).
* You run out of power.