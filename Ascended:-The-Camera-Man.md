## Description
The Camera Man is the first "Ascended" that the player meets. It is a level hazard intended to test and reinforce stealth mechanics for the player. The Camera Man uses a different stealth system than other enemies (described in its own section below). The Camera Man is not something the player is intended to be able to fight. The last major point about the Camera Man is that this is the twisted form of Joan, corrupted by the cult. For information on Joan you can look at the [Main Characters](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Main-Characters) section.

When Joan got turned into one of the "Ascended" his form was corrupted giving them a lanky wiry frame with tangling wires weaving in and out of their body. Their head was replaced with a stage light and lenses and cameras of various types protrude from their body. A long line of cables connect the head of the creature to whichever ventilation duct it came out of. The creature is connected to the building's security system, inhabiting the cameras. 
 
![CameraManActual](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/6126320a-81c0-457b-9967-570396e3b36b)

*Matthieu Benedict, 2024, CameraManActual, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## Camera Man Stealth
The Camera Man is not initially active in the area that it inhabits. It only enters the level when it has detected the player through the camera system, and leaves when it loses track of the player.

The "Halls" location has cameras and ventilation crates scattered around it (often put in locations the player must go through). These cameras are the "eyes" of the Camera Man. They operate using a single simple cone (10 meters in length, 30 degrees in both direction) for their vision. They can move their cone of vision side to side to try to cover a larger area. They also have an indicator light light on them to show the player if the camera can see them. the indicator light works as follows:
- Green: Cannot see player
- Yellow: Sees player not yet detected
- Red: Player seen and is detected

Unlike other view cones in the game, cameras will instantly detect the player if they are not crouched, and will detect the player at a slow rate of 10% detection threshold if they are. If the player is seen the camera will attempt to follow the player's movements to keep the player in its view cone. A rough idea of what a camera in game might look like is included below.

![SecurityCamera](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/df1803d1-c7a0-4420-9ac5-844b59e1b1ca)

*Taylor Lancaster, 2024, Security Camera (Game Ready Asset), [sketchfab.com](https://sketchfab.com/3d-models/security-camera-game-ready-asset-d776ee46e7a5418c868debffe47e53a7)*

Once the player has been detected, a loud roar will play across the map and the player's camera will violently shake. This is to signal the Camera Man entering the level. To enter the level, the Camera Man will open the nearest grate to the player and run to their location. They then try to find the player using their view personal view cone.

## Attributes:

### Speed:
| **Entity** | **Roam / Patrol Speed** | **Sprint / Chase Speed** |
|------------|-------------------------|--------------------------|
| Player     | 3m/s                    | 7m/s                     |
| Camera Man | 2m/s                    | 8m/s                     |

### Attack:
If the Camera Man catches the player the player will immediately die and receive a death animation.

### Health:
The Camera Man is invulnerable to damage for the majority of the game. The exception to this is as a set piece in the later portions of the game.

### Senses:
- Camera Man uses a modified view cone (same shape and length as the camera view cone) that instantly detects the player if the player is caught in it without cover.

### Interactions:
- Camera Man will destroy doors to get to the player (keeping them permanently open)
- If a cultist is standing in the way of the Camera Man, the Camera Man will kill them