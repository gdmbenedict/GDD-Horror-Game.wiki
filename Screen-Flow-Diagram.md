The following section describes the connections between screens in Misère. Below is a diagram showing the connections between screens as well as lists containing options available to the player on each screen.

![GDD_ScreenFlowDiagram](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/a4f59944-dd61-4516-8acc-ccb4f4d163a0)

_Matthieu Benedict, 2024, GDD ScreenFlowDiagram, made using [Draw.io](https://www.drawio.com)_

The diagram is coded using the following colors:
- start -> blue
- menu screen -> black
- gameplay -> green
- prompt -> yellow
- quit -> red

## Title Screen / Main Menu
- New Game (starts a new playthrough)
- Load Game (brings player to load screen)
- Option (brings player to full options / main menu options)
- Quit (quits the game to desktop)

## Gameplay
### Menus
These screens are reached by opening a traditional game menu. 
- Pause Screen (brings player to pause menu)
- Inventory Screen (brings player to inventory menu) 

### Contextual Screens
These screens come about from the player activating something in the game world.
- Puzzle Screen (interacting with a puzzle)
- Terminal Screen (interacting with the terminal

## Load Screen
The Load screen section is broken down into sub menus of playthrough selection as well as save selection.

### Playthrough Select
- Select which playthrough the player wants to play
- Delete playthrough option on top right of screen (uses same screen)
- Back option (returns player to the Title Screen / Main Menu)

### Save Select
- Select which save in a playthrough to load
- Delete save option on top right of screen (uses same screen)
- Back option (returns player to the Playthrough Select screen)

## Full Options / Main Menu Options
- Control settings (Allows player to change game controls at runtime)
- Audio settings
- Graphics settings (requires reload)
- Accessibility settings
- Back option (returns player to the Title Screen / Main Menu)

## Terminal
The terminal (accessed through gameplay) serves a dual function as the save system, and a diegetic way to analyze media files. The following options are available in the terminal screen:
- Save game
- Access logs (accesses data logs and journal entries stored on the terminal)
- Open media file (opens sub menu for media file analysis and modification)
- Modify media file (options for this depend on specific type of file)
- Exit terminal (returns player to gameplay screen)

## Puzzles
Puzzle screen options depend on what puzzle is being solved. Some puzzles may require multiple screens. Options on screen may also vary depending on the puzzle, but all puzzles have an option to exit and return to gameplay.

## Inventory
- Select item (required to open options for items)
- Inspect item (opens inspection screen to player interactions)
- Use item (uses consumable items)
- Equip item (item dependent)
- Discard item
- Exit inventory (returns player to gameplay)

### Inspection
- Move item (allows the player to move the item model in the inspection screen)
- Toggle blacklight
- Back option (moves selection back to inventory screen)

## Pause Menu
- Resume game
- Pause options (opens the pause options sub menu)
- Main Menu / Title Screen option (returns player to the Title Screen / Main Menu)
- Quit (quits the game to desktop)

### Pause Options
- Control settings (Allows player to change game controls at runtime)
- Audio settings
- Accessibility settings
- Back option (returns player to the pause menu screen)