This page describes the general enemy state machine used for most enemies. Mimics and "The Ascended" enemies follow a different AI pattern since they are more equivalent to a level hazard than a standard enemy.

![GDDEnemyStateMachine (3)](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/ebc3e895-85d3-41eb-a9f7-6bd1cca07da0)

_Matthieu Benedict, 2024, GDD Enemy State Machine, made using [Draw.io](https://www.drawio.com)_

### Roaming/Patrolling:
This is the idle state of the enemy. They either roam a designated area or patrol a designated route. An enemy can move from this state to [Alerted] is any of the following occurs.

#### What Triggers it?
- At start of level all enemies start in this state.
- Enemy loses [Alerted] status. 

#### What ends it?
- [Alerted] status for enemy gets triggered

### Alerted:
While in [Roaming/Patrolling] if enemy enters [Alerted] state (detailed in [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) section, it will perform the following:

1. **If player is visible:** Perform alert animation and sound effect combination from list of possible combinations.
   - Duration of combination depends on the specific combination and enemy type, but range from 1 second to 4 seconds to give the player a chance to run away.
   - If more than one enemy can see the player at the same time animation and sound effect combinations are staggered and limited to a total of 3.
2. Enemy, and any other nearby enemies (within 3 meters), enters Alerted mode.
3. Enemy records last known position of the player.
4. Enemy transitions states to [Chasing] or [Searching] state depending on if they can see the player.

#### What Triggers it?
- Player enters enemy's detection area and is detected.
- Nearby enemy (3 meters) is alerted and can see the player.
- Player position is broadcast to the enemy from a farther enemy (30 meters).

#### What ends it?
- Enemy does not see player and does not receive an updated last known position (more info in [Stealth Detection](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Stealth-Detection) section).
- Enemy transitions to [Chasing] state or [Searching] state.

### Chasing:
Enemy attempts to reach the player's position. They move towards the player at their chase speed to try to attack the player. While the player is visible to the enemy, the enemy's last known position for the player is constantly updated.
- The enemy continues to chase the player as long as they can see them.

#### What Triggers it?
This state is triggered if the enemy is in alerted mode and sees the player (or has a last known position for the player), but is not in range to attack.  

#### What ends it?
- Cannot reach the player (determined by pathfinding).
- Does not see the player when last known location is reached, transitioning to [Searching] state.
- Reached the player to attack, transitioning to [Attack] state.
- Alerted mode wears off (see [Alerted]), transitioning to the [Roaming/Patrol] state.

### Searching:
Enemy roams in an area around where the player was last seen (10 meters) and attempts to find them. If the player is found this updates the last known position of the player for the enemy.

#### What Triggers it?
Enemy reaches the last known position of the player, but cannot see the player, or cannot reach the player.

#### What ends it?
- Player is seen, transitioning the enemy to the [Chasing] state.
- Alerted mode wears off (see [Alerted]), transitioning to the [Roaming/Patrol] state.

### Broadcast:
This behavior alerts all enemies in a wide area (30 meters) of the player's location. This plays an animation and sound effect that signals the start of the broadcast, and takes 3 seconds to complete. If it is interrupted by the death of the enemy then the broadcast they were sending does not go off.  

#### What Triggers it?
For broadcast to trigger the following must be true:
- Can see the player.
- Cannot attack the player.
- Attack is not on cooldown.
- No broadcast has been sent in the last 30 seconds.

#### What ends it?
- Broadcast is completed, transitioning the enemy to the [Chasing] state.
- Enemy is killed, transitioning the enemy to the [Death] state (explicitly noted for the interaction with broadcast detailed above).

### Attack:
Enemy attempts to attack the player using the weapon they are carrying. The enemy then checks if their attack is on cooldown, if it is not, the enemy initiates and attack. When an attack is initiated there is a small windup before the attack is performed. This windup depends on the enemy's weapon, ranging from 0.3 seconds to 2 seconds. If the enemy is using a melee weapon, they always hit. If the enemy is using a range weapon they always miss the first shot, then have a 60% chance to hit the player with a projectile every shot after.

#### What Triggers it?
For Attack to trigger the following must be true:
- The enemy can see the player.
- There are no objects in between the attack source and the player.
- Player is in attack range (determined by weapon).
- Player is not already being attacked by a nearby enemy (added to prevent player being completely swarmed).

#### What ends it?
- Player dies, triggering a game over.
- Player exits attack range, triggering a transition to [Chasing] state.

### Death:
In this state enemies become unresponsive and lie in a "death" position on the floor. If the player uses a flare on the enemy in this state, the enemy gets removed from the game. While the enemy remains in the [Death] state, it has about a 10% chance of reviving for every minute the player is not nearby.

#### What Triggers it?
- Enemy reaches 0% health.

#### What ends it?
- Reviving
   - Enemy can revive back into the [Roam/Patrol] state, returning to their usual idle pattern (70% chance).
   - Enemy can revive into the [Play Dead] state, transitioning to that state (30% chance).

### Play Dead:
In this state the enemy retains its death position while waiting for the player to get nearby so it can ambush them. When ambush is triggered it plays an animation where the player is attacked by the enemy, damaging the player.

#### What Triggers it?
This state is triggered by reviving from the [Death] state in to this state.

#### What ends it?
This state is ended when the ambush is triggered, transitioning the enemy into the [Attack] state.


