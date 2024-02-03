The save state in Misère is heavily inspired by the save systems in "Amnesia: The Bunker" and "Alien: Isolation". The save philosophy is a lot closer to older games having save rooms or locations, but more limited. The workings of this save system are details below.

## Saved Information
Misère saves only what it absolutely needs. This is partially done to give progression through the game a more disjointed dream-like feel. The things that Misère saves are listed below.
- Progress achieved in game (which level the player is on)
- Level progress (what sections of the level have been completed, ex: puzzles, interactions, etc...)
- Remaining level resources (what items remain in the level)
- Remaining level enemies (which enemies haven't been perma-killed)
- Player inventory (what the player has on them)
- Storage inventory (what items are being kept in the safe room's storage)
- Info for endings (stats tracked to determine the player's ending)
- Insanity value (the player's insanity level, detailed in the [Insanity](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Insanity) portion)
- Special save conditions (if the save is unique in its context, described in the save mechanics section)
- Timestamp

Some values like player health and location are not tracked in saves because the player can only save in one location, and health is not intended to be persistent.

Misère also has a separate file where it stores overall game progress. Here it saves what achievements the player has gotten as well as the endings that have been gotten in the game.

## Save Mechanics
The mechanics of saving in Misère are more limited than in many games. There are no checkpoints or auto-save (except for the early save described in a section below), and only one save location. To save the game the player must interact with the terminal in the safe room and choose the save option. 

When the game is saved, it saves in one of the 3 save slots available for that playthrough of the game. This save system works like a "first in, first out" queue, removing the oldest save and making a new save. These saves exist to be a backup if a save is corrupted.

### Save and Load Contexts
Saves and loads can also have special properties depending on the context of the game when initiated. This is a feature meant to add a perceived react-ability to the game. If there is a special context to the save when it is generated, it is tagged with a value. When this save is loaded, this will cause the player character to give a voice line acknowledging the this special circumstance. An example of this is when the player is killed for a special load context, and the early save for a special save context. In general load contexts get priority over save contexts.

### Early Save
The Early save is the only auto-save in the game. This save exists to bridge the gap between the tutorial and first save opportunity. the save is generated automatically at the end of the tutorial or if the player decides to skip the tutorial at any point. The save is only visible to the player from the load screen. The first time the player saves the game, this save is deleted. If this save is loaded it plays a special cutscene of the player being confused as to how they got to the safe room from their office. 

## Save File Management

### Loading a Save:
To load a save, the player must open the load save option in either the pause menu or the main menu. From this section they must decide which playthrough they wish to load. Once they decide which playthrough they want to load into, they then can select from one of the three save slots to load.

When loading a save the game will start the player in a short cutscene (normally of the player waking up in the safe room). This cutscene can differ if the game is loaded from a special load context or a special save context.

### Differentiating Saves:
Saves are differentiated using the metrics of game completion (level the player is on) and time stamps of when the save was made. To help differentiate saves visually, there is also an image associated with the save based on the level that the player is on. 

### Deleting Saves:
Both saves and playthroughs can be deleted. When a player is on either the saves or playthrough screens of the load process, they can select the delete option on the top right if the screen. Once the delete option is selected the player can navigate to the save or playthrough they want to delete and select it. This will prompt the player to confirm deletion. Once confirmed the save or playthrough is deleted and the deletion state is reset for the player.

If all saves for a playthrough are deleted, this automatically deletes the playthrough and puts the player back in the normal selection state.

### Corrupted Saves:
To stop corrupted saves the game will do the following.
- Display a loading bar and indicator in UI when game is either saved or loaded
- Display tool tips to player to not turn off the game while loading bar and loading indicator are on the screen
- Prioritize saving and loading over other operations like handling player input
- Attempt to stop program from closing until the save or load operation is done if not stopped through task manager

If a save is corrupted the game will attempt to read it. If the values cannot be correctly parsed / an error is thrown while attempting to read the file, the game will not attempt to load the file. In this case the game will give the player a corrupted save message and ask the player for permission to remove the file. If permission is given the game will delete the file as if the player had selected to delete it.

### Edge Cases:
Due to more limited save compatibilities, there are no edge cases besides the early save, covered in its own section in save mechanics above.

## Version Compatibility
In future versions of the game the load system will be left as it is as much as possible. If there is an update that needs to be done to the save and load system, the update must come with functionality to update previous save files to match the new format.