# Core Principles and Functionality
As outlined in the [UI Style Guide](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/UI-Style-Guide) in accordance with the [Design Pillars](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Design-Pillars) section, the guiding principle with Misère's UI is minimalism. This done both to keep the player tense from information that is not easily accessible, as well as keep the player immersed in the experience by reducing screen clutter. A mockup of this interface is included below.

![GDDHorrorUI](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/cff9a84d-f057-493b-be61-6c54035db794)

*Background: Matthieu Benedict, 2024, HorrorSampleGameplay, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## HUD Elements
Hud elements are kept to a minimum as much as possible. Item resources are only available to be checked in the inventory menu, or through visual queues like seeing the bullets in a revolver's cylinder. Some elements are still important to convey through the HUD though. These elements are listed below:
- **Player health** (through screen effects): Vignette and reduced FOV indicating damaged state. 
- **Stamina bar** (top center of the HUD): Bar displaying remaining stamina.
- **Interaction prompts** (center of screen while intersecting interactable object): Prompt to show object interactivity.
- **Message area** (bottom left): Section of screen to display messages like "Door is locked", or "Your inventory is full", etc...
- **Tutorial area** (middle left): Box area for tutorial text or tool tips.
- **Subtitles area** (bottom center): Area for subtitles.

## Dynamic Elements
Hud elements are kept as dynamic as possible, helping to keep UI on screen to a minimum. All HUD elements are dynamic to an extent.
- **Player health**: Vignette only appears when the player is damaged.
- **Stamina bar**: Only appears when the player is below full stamina.
- **Interaction prompts**: Only appears when the player is looking at an interactable object.
- **Message area**: Messages only last for 5 seconds and begin fading away after 3 seconds.
- **Tutorial area**: Only active during the tutorial.
- **Subtitles area**: Messages only last when non-ambient sounds are playing (settings for these can be changed to make them appear more or less frequently).

## Examples and Inspirations
Inspiration for HUD elements are other games with minimal and dynamic HUD designs. Mainly "Escape from Tarkov" (EFT) and the "Metro" series. Some pictures of their HUDs are shown below.

For required prompts for interaction the Metro series has a good example of minimalist UI

![MetroButtonPrompt](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/7c0b87ff-e8c2-40b6-8228-0157b9630081)

*Exotek, 2014, 100% Achievement Guide | Walkthrough, [steamcommunity.com](https://steamcommunity.com/sharedfiles/filedetails/?id=463951675)*

EFT has a lot of dynamic HUD elements meant to keep the screen looking clean. This is an inspiration for the dynamic elements of the HUD in Misère.

![EFT_HUD](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/95775150-f0bc-4866-8cc2-a2ecffee9ca4)

*LilTweezy, 2024, Add Weight, Health, Hydration, & Energy to "Always show interface elements", [escapefromtarkov.com](https://forum.escapefromtarkov.com/topic/115634-add-weight-health-hydration-energy-to-always-show-interface-elements/)*

EFT is also the main inspiration for how damage is displayed

![ESCAPE-FROM-TARKOV-DAMAGE-SCREEN](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/f15be7f1-aeaa-408e-b8f7-649fada8b726)

*Gal, 2024, Escape From Tarkov Review, [corrosionhour.com](https://www.corrosionhour.com/escape-from-tarkov-review/)*

## Messages Area
This area of the screen (located bottom left) is reserved for system messages to the play. Through normal gameplay this is used to deliver short messages (normally for why a player can not do something) to the player. These messages appear in the space for 3 seconds, and fade away over the next 2 seconds. If too many messages populate the box, the oldest messages are removed to make space for new messages. The behavior of the box can be influenced by the player's insanity score (more details in the [Insanity](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Insanity) section).

## Subtitles
This area of the screen (bottom middle) is reserved for subtitles. These are displayed when a sound is happening as an accessibility option for players who have impaired hearing or want to have subtitles on. The types of sounds displayed in subtitles can be changed in the accessibility options. Like other game systems, subtitles are affected by the player's insanity score (more details in the [Insanity](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Insanity) section).