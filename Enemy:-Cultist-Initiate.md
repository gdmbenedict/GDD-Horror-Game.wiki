The cultist initiate is the basic enemy of Misère. Though they are the easiest enemy to deal with, they still pose a threat to the player character since 3 hits from them is all it takes to kill the player. Often cultists are found in small groups of 2-4, presenting a challenge for the player to overcome using force, or stealth (stealth systems described in the [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) section). For more background information on the cultist, you can read their entry in the [Setting](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Setting) section of the GDD under Narrative Design.

![Cultist](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/3aa00b96-6184-4ec1-bf5b-ab4c52938c66)

*Matthieu Benedict, 2024, Cultist, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

### Speed:
| **Entity** | **Roam / Patrol Speed** | **Sprint / Chase Speed** |
|------------|-------------------------|--------------------------|
| Player     | 3m/s                    | 7m/s                     |
| Initiate   | 2m/s                    | 6m/s                     |

### Attack:
- Cultist Initiate equipped with knife, deals 1 health damage to the player.
- Fast attack speed, attack animation 1 second with short 0.3 second cooldown.
- Attack range is very short, only 0.3 meters.

### Health:
Like the player character, Cultist Initiates have 3 units of health.

### Senses:
- Standard vision detection cone described in the [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) section. 
- Medium Sound detection described in the [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) section (out to about 15 meters for medium or small sounds). 

### Interactions:
- Can open door that are interactable and not locked, but will not do so unless the enemy state machine (described in [Enemy State Machine](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy-State-Machine)) gives them an objective that requires doing so.
- If in alerted mode (described in the [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) section) and alone, the cultist initiate will seek out other cultists to pair up with.
