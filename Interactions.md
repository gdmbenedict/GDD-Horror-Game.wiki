# Interactivity Summary

## Scope
In broad terms, the player can interact with:
- Doors and Passages 
- Buttons and Switches
- Objects (both in the game world and in inventory)
- Enemies (through combat)
- Puzzles (in individual puzzle screens)
- Terminal (file manipulation)

## Indication
For interactions that take place in the game world, a UI button prompt will appear over or by the object. Puzzles that are out in the world also use the interaction prompt to open their "puzzle menu". An example of an interaction prompt is found below. Additionally a mockup of an interaction prompt can be found in the [In Game HUD](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/In-Game-HUD) section under User Interface.

![MetroButtonPrompt](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/7c0b87ff-e8c2-40b6-8228-0157b9630081)

*Exotek, 2014, 100% Achievement Guide | Walkthrough, [steamcommunity.com](https://steamcommunity.com/sharedfiles/filedetails/?id=463951675)*

Interactions that take place outside of the game world, such as puzzles and inventory interactions, take place in their own "menus" with their own prompts (more details in the puzzle section below)

## Controls
Everything that is interacted with in the game world (other than combat) can be interacted with using the interact button (detailed in the [controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls) section). Interactions in menus have their own controls, often the menu controls (also detailed in the [controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls) section), or custom controls for the interaction.

# Types of Interactions
Interactions are broken down into types listed in the scope of the interactivity summary. They are listed below in more detail.

## Doors / Passageways
- Doors and passages are generally about 2.2 Unity units tall (~6.6 feet in game scale)
- Doors are opened and closed using the interaction button (detailed in the [controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls) section)
- Door can be locked (to bar progress). If locked it will unlock automatically if key is in inventory, or required puzzle is solved
- Non-Interactable door are boarded up
- Enemies can open doors that are interactable and are not locked
- Doors can re-lock themselves temporarily for story reasons

## Buttons and Switches
- Interacting with buttons and switches calls a method and animation associated with that button or switch
- If the effect of the button or switch is not evident a sound will play to indicate something has happened
- Buttons and switches are only interactable with the player

## Objects
- objects can be found out in the world and on killing enemies (they drop items they have)
- objects can be picked up and added to the player's inventory
- consumable objects can have affects tied to them
- some objects are special objects that are tied to puzzles the player must solve

### Inventory
The Inventory is the interface through which most item interactions take place. The inventory allows the player to examine objects, and eventually the player gets a blacklight feature that allows them to reveal more in item inspection (inventory controls are detailed in the [controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls) section). 
- 8 total inventory slots
- 2 equipment slots (weapons)
- items and equipment can be inspected when selected to move the model around
- flashlight and UV flashlight take no space
- key items take up one slot
- large items take up one slot
- medium items can stack up to 2 per slot
- small items can be stacked up to 5 per slot
- items can be dropped from player inventory and picked up again afterwards

## Puzzles
Puzzles are functionally mini-games played through menus. The particulars of each puzzle differs, but a legend of controls will indicate what buttons are mapped to as well as their function (diabetically presented where possible). A good example of this are puzzles in Signalis. Some examples of what a puzzle would look like are included below

![SignalisPuzzle1](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/2a1815c0-4627-476b-b49e-35e85d42e4ca)

*Redrum1917, 2024, I like puzzles in Signalis. But this puzzle can go f___ itself, [reddit.com](https://www.reddit.com/r/signalis/comments/11nnqbg/i_like_puzzles_in_signalis_but_this_puzzle_can_go/)*

![SignalisPuzzle2](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/fc1fb684-ce47-41cd-8cff-54466f2c4323)

*JIN, 2024, SIGNALIS First Playthrough Walkthrough, [steamcommunity.com](https://steamcommunity.com/sharedfiles/filedetails/?id=2880789700)*

![SignalisPuzzle3](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/430cacb0-8f71-4cad-90a1-c8e699f8b25a)

*Peter Hunt Szpytek, 2024, Signalis: X-Ray Puzzle Solution | Blank Key Card Puzzle, [gameranx.com](https://gameranx.com/features/id/420808/article/signalis-x-ray-puzzle-solution-blank-key-card-puzzle/)*

## Terminal
The terminal is a source of information for the player. The player can bring back files like videos and audio files on floppy disks and analyze them on the terminal. This is done by opening files, and going through them for information in a way not dissimilar to "Her Story" by Sam Barlow. The major differentiator is that there is an added ARG element. Some information is obscured in data and is only revealed once the player modifies some values. Examples of these would be pitch and playback speed for audio, or the brightness on a picture. 
