This section sets out general styling guidelines for the UI in Misère. Where the needs of a specific element clash with the general guidelines, it is recommended to go with the specific needs of the individual element.

## General
One of the guiding philosophies with the UI in Misère is to keep the player in the afraid of the unknown (according to the [Design Pillars](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Design-Pillars) section). To achieve this goal, the UI elements (especially in game) are kept to a minimum, and generally as diegetic as is feasible. For example, if the player wants to check the ammo in their pistol they check the cylinder instead of having a HUD element for it A good example of this in games is the UI in the Metro series.

![MetroUI](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/3bd28914-9289-47e0-a556-0b7f6d71edf6)

source: [medium.com](https://medium.com/super-jump/why-the-stealth-in-metro-2033-redux-is-so-immersive-9d113b8a269)

For required prompts for interaction the Metro series also has a good example of minimalist UI

![MetroButtonPrompt](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/7c0b87ff-e8c2-40b6-8228-0157b9630081)

source: [steamcommunity.com](https://steamcommunity.com/sharedfiles/filedetails/?id=463951675)

## Visual Theme
Since the game is set in an investigative role during the 1980s, UI elements are modeled to look like the tools that an investigator from the time period would use. For example: the main menu is styled as an investigator's evidence board, graphical options are shown on a nearby 1980s box computer, and audio options are displayed on a tape recorder device. A good example of this is Alan Wake II (though this would contain menu options in Misère).

![AlanWake2_EvidenceBoard](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/f16f0b64-5f44-4b17-bacb-1594f1cac8e8)

source: [playstationtrophies.org](https://www.playstationtrophies.org/game/alan-wake-2/guide/how-to-complete-parade-float-overlap-ritual-watery)

## Color Palette and Contrast
Like most of the game, the base color palette for UI in Misère is monochrome whites, greys and blacks as well as beiges, and browns. For menus that exist outside the context of the game world (ex: main menu, pause menu, load game, etc..) this is generally the monochrome colors to distance it from an in-game context. For diegetic menus and UI brown color palettes are preferred to convey a sense of being worn down and old.

Highlights are used as described in the highlights and Navigation section. Both in game and in menus, the color of the highlight is dependent on the player's level of sanity. When a player has a low insanity score the highlight is blue to evoke reason and higher thinking. As the player gains insanity through their runs the color of the interactive element highlights shifts from the blue of the player to the red of enemies, and settles on purple, indicating corruption of the player. This effect is present in both diegetic and non-diegetic menus.

![Blue to purple gradient](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/e7d151ee-6c1b-484c-87be-4f86783502be)

## Interactive Elements
Interactive elements in game menus are styled after analogue devices in the 1980s. Buttons and toggles are styles like analogue buttons of a cassette player, and sliders are styled like knobs. When an option is selected/hovered over in a menu it gives a glow and pulsing effect as described in the highlighting and navigation section. If the option is clicked the analogue button is pushed. In the case of a toggle this changes the state of the button from down to up and vise versa. For a knob this turns the knob. 

## Highlighting and Navigation
Highlights to indicate what option is selected add a visual glow effect as well as a pulsing effect to help players that have trouble differentiating colors or tones. 

## Typography/Font
The font used throughout most of the game for UI elements in Misère is BaskerVille Handcut because it was a popular and professional looking font in the 1980s. This can however be changed as part of the insanity effects (described in the [Insanity](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Insanity) section). 