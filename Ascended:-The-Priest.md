## Description

The Priest is the final fight in the game, and the "final form" of Preater (found in his own portion of the [Main Characters](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Main-Characters) section). The boss battle is intended to test the player's capabilities in all major activities in the game; Being, stealth, investigation & puzzles, and combat. 

![ThePriest](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/3b723651-b4d3-4ec4-b910-53847ab7f29b)

*Matthieu Benedict, 2024, ThePriest, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## The Priest Boss Fight
The boss fight with the Priest is split in to two phases. The first phase focuses on stealth and puzzle solving, the second phase is geared around combat.

### Phase 1
In this phase the ritual to turn Preater into the priest is underway, making the Priest immune to all attacks. while Preater is changing and  he is chasing the player trying to kill them. During this the player must sneak around (to avoid Praeter and his cultists) and find the pieces for the operating mechanism of a arcane control device. Once the operating mechanism is assembled, the device can be turned off interrupting the ritual. This melds the ascended Preater with the other cultists in the boss arena turning them in to an abomination that is fusing in to the wall, and starts the next phase of the boss fight.

### Phase 2
In this phase the player must kill the resulting abomination from phase 1. The creature has an extraordinary amount of health, and large range attacks which keeps the pressure on the player. The boss can attack using large sweeping tentacle attacks, and can control the environment itself, making bony spike growths, and other hazardous surfaces. Whenever the boss takes damage it recedes into the surface of the pit and immerges somewhere else in the arena. Once the boss is defeated, it initiates the final sequence of the game where the player sees the results of their playthrough.

## Attributes:

### Speed:

During phase 1 The Priest moves with the same speed as the player (shown in the table below); However, during phase 2 the Priest does not move traditionally, and does not have movement speed. Instead the priest teleports to set positions around the boss arena.

| **Entity** | **Roam / Patrol Speed** | **Sprint / Chase Speed** |
|------------|-------------------------|--------------------------|
| Player     | 3m/s                    | 7m/s                     |
| Priest     | 3m/s                    | 7m/s                     |

### Attacks:

The Priest attacks by altering the environment and with long range tentacle attacks.

#### Tentacle Attack:
- Attacks with long range tentacles (range of 5 meters).
- Deals 1 damage to the player.
- Animation to activate this attack takes 1 second.
- Cooldown for the attack is 2.5 seconds.

#### Explosive Growths:
- Small area of effect attack.
- Deals 2 damage to the player.
- Animation takes 2.5 seconds to activate (growing ichorous flesh bubble).
- Cooldown for this attack is 5 seconds.

#### Hazardous Alteration:
- Large area of effect attack.
- Deals 1 damage to the player.
- Animation to activate this takes 3 seconds (flesh growths form on the floor and burst open with boney spikes).
- Spikes remain on the floor as a continuous hazard for 15 seconds.
- Cooldown for this attack is 15 seconds.

#### Terrain Collapse:
- Medium area of effect attack.
- Deals 4 damage to the player (instantly killing them).
- Activation time on this attack takes 6 seconds. 
- Cooldown time in this attack is 30 seconds.

### Health:

In phase 1 of the fight, the Priest does not have health since it is unkillable. In phase 2 of the fight, the Priest has 20 health units.

### Senses:

During phase 1 of the fight the Priest augmented senses, using the standard detection described in the [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) though with a larger range on detection types. 
- Enhanced vision detection cone (about 15m)
- Enhanced sound detection radius (about 25m)

During phase 2 there is no opportunity for stealth and no stealth detection.

### Interactions

Since this "Ascended" is purely a boss fight there are no special interactions planned outside of the normal boss arena.