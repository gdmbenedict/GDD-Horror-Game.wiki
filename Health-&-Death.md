# Health
Player health in Misère is low to help players stay in a tense state. The player has 3 units of health they can lose before they die (dying on the forth instance of damage).

## Losing Health:
A player loses health generally through either taking damage during combat or for getting caught in a trap. These can do a variable amount of damage to the player, but are generally 2 or lower. Players can also encounter monsters towards the end of the game; However, if these monsters successfully attack the player, the player immediately dies.

## Gaining Health:
If the player is damaged they can restore their health one of two ways: 
* The medical kit
* Vials of tainted blood

The medical kit is located in the safe room and allows the player to top up their health before returning to the level outside. This method restores repeatable and has unlimited uses, but is only available in the safe room.

Vials of tainted blood are available as an item found throughout the apartment complex. Using a vial fully heals the player but increases their level of insanity (detailed in the [Insanity](https://github.com/gdmbenedict/GDD-Horror-Game/wiki) section).

![TaintedBloodVial](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/5259a83a-5d74-44f7-be0a-393855433247)

*Matthieu Benedict, 2024, TaintedBloodVial, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## Health Indicators:
Health Indicators in Misère try to keep to the minimalistic visual design of the HUD set out in the [In Game HUD](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/In-Game-HUD) section. With that in mind health indicators are designed to be more diegetic, being conveyed in three different ways:
* Red vignette applied to the screen
* Closing FOV
* The player character's grunts of pain

Each of these gets worse the lower health the player is, and the pained grunts from the player character can allow enemies to detect them.

## Feedback on Health Changes:
On taking damage the following occurs:
- Visual UI element change to their new state
- Red flash screen
- Loud grunt of pain from the player character

When healing:
- Player character lets out a sigh of relief 
- Game clear the visual indicators of damage from the player's screen.

# Death
When the player dies they gain some insanity (detailed in the [Insanity](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Insanity) section) and receive a quick death cutscene. The cutscene they watch is a first person perspective of being killed and the accompanying appropriate audio for the sound. These animations are made keeping in mind that monsters should only be partially seen. A good example is the death animations in Amnesia: The Bunker. A video showing off the death animations in the game can be found [here](https://www.youtube.com/watch?v=CN8NBf62gks&t=44s).

After the player's death animation, or if the player dies in a way not directly associated with a death cutscene (ex: falling to their death or hitting a kill-plane), the screen fades to black and displays the message "you died". During this screen the player can also hear a solitary church bell chiming in the distance. From here the player can choose to quit the game or load one of their saves.

