### Stealth System:
All enemies independently track if the player is detected. They do this by tracking an "Altered" mode. This alerted is a boolean that tracks if the enemy is hunting the player. To alert an enemy, that enemy's detection threshold (a 0-100% scale) must reach 100%. When alerted the enemy must reach a 0% threshold to lose the alerted mode. An enemy can gain alerted mode through detecting the player, secondary detection, or through a broadcast from another enemy. Each is explained below:

#### Detection: 
Detection is the most complicated way. It incorporates both checking locations for visuals and sounds. Visual detection is described below along with an illustration of detection areas. Of note to remember is that **detection rate is halved when player is sneaking**.

![StealthDetection](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/39dc5d87-df4d-4aa0-8a0d-9f924a229c24)

_Matthieu Benedict, 2024, GDD Stealth Detection, made using [Draw.io](https://www.drawio.com)_

Detection areas are split up in to cones and spheres around the enemy, these are shown on the illustration. If the player is within one of these zones (unless there is an object blocking line of sight) they begin to get detected. Detection rate of the areas are split up by color.

1. **Red:** High detection area, the player entering this area immediately detects the player.
2. **Yellow / Orange:** Medium detection area, player is detected quickly at a rate of about 50% detection threshold per second.
3. **Green:** Low detection area, player is detected at a rate of about 25% detection threshold per second.
4. **Blue:** Detection exclusion zone, no detection takes place in this area regardless of other detection zones.

#### Secondary Detection:

If an enemy is within 3 meters of another enemy and detects the player, this detection propagates to the enemies in the 3 meter radius. If the player is in the line of sight of the enemy that received the propagated detection, that enemy acts as if it had detect the player. Otherwise the enemy enters the searching state [Enemy State Machine](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy-State-Machine).

#### Broadcast:

If an enemy sends out a detection broadcast (described in [Enemy State Machine](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy-State-Machine) section) then all enemies within 30 meters of that enemy detect the player and enter the chasing state (described in [Enemy State Machine](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy-State-Machine) section) to try to reach the player.

#### Audio Detection:
If a loud sound is emitted by the player or an environmental factor it alerts nearby enemies and gives them a false player location based on the location of the sound emission. Enemies then enter the searching state (described in [Enemy State Machine](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Enemy-State-Machine) section) and explore the area for the source of the sound.

### Losing Alerted:
An enemy loses the alerted state when their detection threshold returns to 0%. Detection threshold degrades at a rate of 5% per second if no event to raise the detection threshold occurred that frame.

### Stealth Feedback:
Player's insight in to current state of an AI's detection is very limited. This is to keep in line with the [design pillars](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Design-Pillars) outlined in their own section. To maintain the unknown, the player can only tell that they are being detected by contextual voice lines and animations. There is no GUI or non-diegetic indicators for detection. 
