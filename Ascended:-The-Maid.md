## Description

The Maid is the second "Ascended" encounter in the game. It acts as a level hazard intended to test the perception and investigative abilities of the player. The Maid is unlike other enemies in the game in that is does not actively chase or hunt the player, and is not something the player can engage in combat with. Instead, the Maid sets out traps and ambushes for the player to trigger (described in its own section below).

The woman who would be the Maid received a form fitting for their wish to be able to work faster and remain unseen. Now the twisted creature exists in the physical world as a writhing mass of tentacles covered in eyes and sharp fangs. But their new form had drawbacks, having developed amphibian skin as their primary breathing method, and now needing to be in water to remain alive. Having taken the apartment building's old laundry room, the Maid now uses it as their hunting grounds, ambushing anyone unlucky to cross their path in the waters.

![TheMaid](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/e1a13487-c3ff-482a-a8d3-4bd7c299cef3)

*Matthieu Benedict, 2024, The Maid, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## Maid Ambushes

Rather than chasing the player, the Maid sets out ambushes for them. Ambushes can only happen in set locations (often choke points in the level) and the active locations at a given time are randomized. These ambushes consist of a cutscene and damage applied to the entity that triggers the ambush. The animation that plays is dependent on the location (ex: by washing machine, in water, by ceiling crate, etc...), but the damage done is always 1 unit of damage. To give the player a chance to avoid these ambushes, they each have a tell (also dependent on location) which indicates that the ambush location is active and will damage the player if they get too close. A good example of this is the drooling vent in Alien: Isolation (image found below).

![AmbushTell](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/2e050998-b127-4498-baa6-b800dcdd058d)

*GTramp, 2024, Alien:Isolation, [Moby Games](https://www.mobygames.com/game/68903/alien-isolation/screenshots/windows/736077/)*

## Attributes:

### Speed:
The Maid does not move, run, or chase the player. So it has no movement speed.

### Attack:
Activating an ambush does 1 unit of damage

### Health:
The maid is invulnerable to damage.

### Senses:
The Maid does not detect the player unless the player activates a trap

### Interactions:
- The Maid's ambush will activate if cult members get close to the ambush location (this deals damage to the cultists).
- An ambush can be "disarmed" if the player shoots the ambush location with a ranged weapon (causing it the ambush to go off).