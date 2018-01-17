## Brainstorming

Brainstorming for ~my [Ludum Dare 39](https://ldjam.com/events/ludum-dare/39) entry~ something.

### General gameplay

oh no poor robot has to get out of an \~evil lab~ and their battery keeps running out.

what will they ever do?

### Tech stack

* C
* SDL2

### Mechanics

(Note: All key bindings listed are _defaults_. It should be configurable.)

* Power meter
  - Goes down continuously at a fixed rate.
  - Goes down by a fixed amount each time you go through a door.
  - Goes up when you get a battery. (All batteries are a fixed percentage of power.)
* Movement is a simple square grid (North/South/East/West). Defaults: <kbd>WSDA</kbd>.
* Push a moveable block by walking towards it when you both adjacent to and facing it.
* Interact with an object by pressing a certain key (default: <kbd>E</kbd>) while adjacent to and facing it.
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
    - Have multiple levels of reflectance for future flexibility, but use `reflectance > 0` for now for simplicity.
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
  - No blocks smaller than a tile.
  - All items can be picked up and carried. Items _may_ have other functions when you interact with other objects while holding them.
* Needs ray tracing for determining if something is in a camera's direct line of sight.
  - Will not handle reflections.
* Needs ray tracing for determining if the laser points at the camera.
  - Can be vastly simplified, since we just need to check one path from the laser, through any reflections (at predetermined angles), until it hits an obstruction, then check if that obstruction is the camera.

#### Map design

* Tiles are 30x30px
* Map is 800x600px &mdash; aka 26x20 tiles.
* Should probably scale up to a larger screen but honestly I'm fucking lazy and I'd like this to eventually get finished lmao.

### Win conditions

You win if you go through the final door before you run out of power.

Yay, you saved the robot!

### Lose conditions

You lose if any of the following happens:

* You are within a camera's line of sight. (See [Mechanics](#Mechanics).)
* You run out of power.