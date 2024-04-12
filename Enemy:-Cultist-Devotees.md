Like the Cultist Initiate (described in the [Cultist Initiate](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy:-Cultist-Initiate) section), the Cultist Devotee is a normal enemy, though a rare one. They are mangled cult members that have gone through transformative rituals, and have gained otherworldly powers because of it. They tend to be more solitary than the Initiate, and often can be detected by their constant mutterings to themselves. They are intended as stealth challenge for the player since they are harder to fight than the Cultist Initiate. For more background information on the Cultist Devotee you can read their entry in the [Setting](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Setting) section of the GDD under Narrative Design.

![EliteCultist](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/fdae4265-0c5b-4c84-937e-ac1164b77044)

*Matthieu Benedict, 2024, Elite Cultist, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

### Speed:
| **Entity** | **Roam / Patrol Speed** | **Sprint / Chase Speed** |
|------------|-------------------------|--------------------------|
| Player     | 3m/s                    | 7m/s                     |
| Initiate   | 3m/s                    | 7m/s                     |

### Attack:
Cultist Devotees have 2 attacks, one ranged and one melee.

**Melee:** 
- Claw attack that deals 2 units of damage to the player.
- Medium attack rate, animation taking 2.5 seconds, and cooldown is 1 second.
- Range of 1 meter with attack

**Ranged:**
- Ichor projectile attack that deals 1 unit of damage to the player.
- slow attack rate, animation takes 1 second, but cooldown takes 5 seconds.
- range of 15 meters.

### Health:
Cultist devotee has double the health of a Cultist Initiate, putting it a 6 health units.

### Senses:
- Standard vision detection cone described in the [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) section. 
- small Sound detection described in the [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) section (out to about 7 meters for medium or small sounds and 20 meters for loud sounds). 

### Interactions:
- Can open door that are interactable and not locked, but will not do so unless the enemy state machine (described in [Enemy State Machine](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy-State-Machine)) gives them an objective that requires doing so.