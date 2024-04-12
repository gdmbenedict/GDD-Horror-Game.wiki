The following page is summary of enemies. For specific enemies you can click on the links below.

### Regular Enemies:
- [Cultist Initiates](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy:-Cultist-Initiate)
- [Cultist Devotees](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy:-Cultist-Devotees)

### Special Enemies / Bosses (Ascended):
- [The Camera Man](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Ascended:-The-Camera-Man)
- [The Maid](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Ascended:-The-Maid)
- [The Grounds Keeper](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Ascended:-The-Grounds-Keeper)
- [The Jock](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Ascended:-The-Jock)
- [The Priest](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Ascended:-The-Priest)

## Appearance / Aesthetic:
Enemies in Misère help reinforce the theme of corruption and impurity. Each of the enemies is in some way corrupted by "The Entity" that controls the [Ceder Ive](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Setting) apartment complex. This level of corruption depends on the enemy, ranging from the initiates which are recognizably human, to the "Ascended" which have shed their human form and at most have a face. This would be done through employing body horror in the character design, and the addition of a grungy shady effects.

![EliteCultist](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/fdae4265-0c5b-4c84-937e-ac1164b77044)

*Matthieu Benedict, 2024, Elite Cultist, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## Enemy Stats Comparison Table

| **Entity**           | **Walk/Patrol Speed** | **Run/Chase Speed** | **Health** | **Attack Range**                                          | **Attack Rate**                                    | **Attack Speed**                                 | **Attack Damage**                                  | **Senses**                            |
|----------------------|-----------------------|---------------------|------------|-----------------------------------------------------------|----------------------------------------------------|--------------------------------------------------|----------------------------------------------------|---------------------------------------|
| Player               | 3m/s                  | 7m/s                | 3          | _NA_                                                      | _NA_                                               | _NA_                                             | _NA_                                               | _NA_                                  |
| Cultist Initiate     | 2m/s                  | 6m/s                | 3          | Melee (0.3m)                                              | Melee = 0.3s                                       | Melee = 1s                                       | Melee = 1hp                                        | Vision (normal), Hearing (normal)     |
| Cultist Devotee      | 3m/s                  | 7m/s                | 6          | Melee (1m),  Ranged (15m)                                 | Melee = 1s, Ranged = 5s                            | Melee = 2.5s, Ranged = 1s                        | Melee = 2hp, Ranged = 1hp                          | Vision (normal), Hearing (Enhanced)   |
| The Camera Man       | 2m/s                  | 8m/s                | _NA_       | Melee (2m)                                                | _NA_                                               | _NA_                                             | Melee = 4hp                                        | Vision (Enhanced)                     |
| The Maid             | _NA_                  | _NA_                | _NA_       | *Trap (0.5m r)                                            | _NA_                                               | _NA_                                             | Trap = 1hp                                         | _NA_                                  |
| The Grounds Keeper   | _NA_                  | 10m/s               | _NA_       | Melee (2m)                                                | _NA_                                               | _NA_                                             | Melee = 4hp                                        | _NA_                                  |
| The Jock             | _NA_                  | 6m/s                | _NA_       | Melee (2m)                                                | 1s                                                 | 1s                                               | Melee = 2hp                                        | _NA_                                  |
| The Priest (Phase 1) | 3m/s                  | 7m/s                | _NA_       | Melee (1m)                                                | Melee = 0.3s                                       | Melee = 1s                                       | Melee = 2hp                                        | Vision (Enhanced), Hearing (Enhanced) |
| The Priest (Phase 2) | _NA_                  | _NA_                | 20         | Melee (5m),  *AOE 1 (0.25m r), AOE 2 (NA), *AOE 3 (1m r), | Melee = 2.5s, AOE 1 = 5s, AOE 2 = 15s, AOE 3 = 30s | Melee = 1s, AOE 1 = 2.5s, AOE 2 = 3s, AOE 3 = 6s | Melee = 1hp, AOE 1 = 2hp, AOE 2 = 1hp, AOR 3 = 4hp | _NA_                                  |

'*' means attack radius rather than range

## Enemy Damage Feedback:

Feedback on damaging enemies is fairly standard and simple. They comprise of a damage animation and a "hurt" sound from a list of available ones for the enemy. The damage animation should be a directional based hit reaction, but doesn't need to be anything super fancy since the aesthetic of the game leans more in to a limited graphical style.

In addition to the initial animation, enemies that have been hit will also bleed to help signify that they have been hit. This can be done with a primitive particle system.

## Enemy Death:

When an enemy reaches 0 health they enter their "Death" state (described in more detail in the [Enemy State Machine](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy-State-Machine) section. This is more of a dormant state for the enemy where they are not actively pressuring the player. But this state is not permanent, letting enemies potentially get back up after the player leaves, or play dead and ambush the player the next time they come through the room. The player can permanently kill the enemy if the player kills them with the flare gun, or uses a flare on the enemy's body after they defeat it.

## Enemy AI:

The AI for enemies is generally outlined in the [Enemy State Machine](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy-State-Machine), and [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) sections. For the Ascended enemies, their behaviors are described on their own pages.
