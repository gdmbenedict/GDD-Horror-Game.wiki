# Controls

[Game Title] has different controls for each of the styles of gameplay it incorporates. These boil down in to 3 control schemes for standard gameplay, inventory / menu controls, and "media" controls. Control schemes are broadly customizable, allowing for re-mapping using game engine input systems. Below is a list of the default control schemes and what they do.

## Standard Controls

This is the set of controls for the bulk of the gameplay, and the only set of controls for "out of menu" gameplay. It follows standard controls for a basic FPS game. The image below visualizes the controls.

![Standard Controls](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/bd8d661a-1e87-4650-b83b-20255430bab9)

The major aspects of the controls scheme are broken up into color coded sections.
- Green -> Movement controls
- Light Blue -> Movement modifiers
- Dark Blue -> Interaction
- Red -> Combat controls
- Yellow -> Equipment Controls
- Purple -> Sneaking Controls
- White -> Menu Keybinds

### Movement:
Movement is controlled by the industry standard WASD keys for moving the player character according to the player's perspective. The camera's direction is controlled by the mouse.
- W -> forward
- S -> backward
- A -> left
- D -> right
- Mouse -> camera direction.

### Movement Modifiers:
Movement modifiers are controls which alter the basic movement without altering other major systems. This means the jump action as well as the run modifier to movement.
- Shift -> run
- Space -> jump

### Interaction:
Interactions are a set of more complex actions that are context dependent. This means anything from a range of opening a door to picking up an item are handled through activating this control.
- E -> interact

### Combat:
Combat in [Game Title] is dependent on what the player has equipped. This can range from a melee weapon like a fire axe, or a ranged weapon like the player's pistol. Standard attacks are made using the left mouse button. The right mouse button's function is dependent on what is equipped, and can be aim down sights, a heavy attack, or an alternate use for the equipment. In the case of an equipment that needs to be reloaded or recharged, the R key handles that functionality.
- Left Mouse -> attack
- Right Mouse -> ADS / Heavy / Alternate
- R -> Reload

### Equipment:
What the player has equipped is important to the gameplay, so a there are a few ways to change what the player has equipped. The player can press one of the number keys tied to their equipment slot (1-4) or the player can cycle through their equipment using the mouse's scroll wheel. For the purpose of the scroll wheel slots 1 and 4 are connected for a smooth transition to the next equipment.
- Number Buttons -> equip slot #
- Scroll Wheel -> cycle through equipment

### Sneaking:
In [Game Title] it can be advantageous for a player to sneak, so basic sneaking controls are in the game. This just involves changing to and from a sneaking state and both standard version of this feature are implemented to allow the player to pick which they would prefer using.
- C -> Toggle Sneak
- Ctrl -> Sneak (while held down) *Overrides current sneaking mode

### Menus:
These keybinds open their respective menus. The pause menu where settings can be accessed and changed, and also handles providing a load save feature to the player (saves can only be made in the safe room). The pause menu also stops the progression of time in the game. The Inventory menu does not stop time, and can be used to look through what the player is carrying and can be used to change what the player has equipped.
- Esc -> Pause Menu
- I -> Inventory Menu

## Inventory / Menu Controls
These controls handle navigation through menus in the game. These menus can be entirely navigated and used with only a mouse, but keyboard options are available for those who prefer to navigate with a keyboard. Unlike the other control schemes in the game this one cannot be changed by the player. The picture below shows the control scheme.

![Menu Controls](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/eb85320e-b015-42fb-abab-e4e9cf7afc6e)

The controls have been color coded like in the previous section, however they are each individually labeled. These controls are split into general menu controls and Inventory controls (which are slightly different but still menu navigation).

### Basic Menu
The controls for the menus are designed to work primarily with the mouse. When an option is clicked it is selected and its value can be changed. Alternatively the keyboard can be used according to the controls below. The general layout of the menus will be a list of options / menus for the player to choose from.
- Move Up -> W / Up arrow
- Move Down -> S / Down arrow
- Select Option / Menu -> E / Enter / Mouse Click
- Back / Exit -> Esc
- Increase Value -> D / Right arrow
- Decrease Value -> A / Left arrow


### Inventory Controls
The inventory is like most other menus in the game, using WASD to move the selector around and be exited using the escape key. Unlike other menus, selecting items from the player's inventory opens a item sub menu that allows the player to equip the item (if it is equipment), inspect the item, or drop the item. Item inspection is a key part of the investigation gameplay, and later the player gain a blacklight which can be used to reveal invisible markings on item models. Extra keys are added to the basic menu to accommodate this part of gameplay (shown in pink on the controls diagram). A rough layout of the inventory menu is included below.

![Iventory](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/4f5bad46-67ff-49a0-9f1c-1867386f697b)

## Media Controls

[Game Title] requires looking through media files to find clues. This is done through the terminal in the safe room, and has a set of controls to help edit media files to find the hidden messages and codes contained therein (often used as keys to continue progression).

Media files are accessed using entering a keyword to access the file, and then choosing which program the player wishes to open that media file in. Once opened, editing options are shown in the program to the player. These options generally include using the left and right arrow keys (or A & D keys) to control the direction and speed of playback, and the up and down arrow keys (or W & S keys) to modify attributes of the media file in the program.