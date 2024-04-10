_Note: Any mentions of stamina % are referencing % of maximum stamina._

# Resource Mechanics

## Stamina
Stamina is a resource managed by the player that allows them to perform strenuous actions like running, jumping, and using melee weapons.
* Regenerates at a rate of %10 while not performing strenuous actions.
* When low on stamina the player character starts panting which creates an audible sound that enemies might hear.
* When the player runs out of stamina completely, stamina regeneration only starts 3 seconds later.
* If player performs an action that would cost more than their remaining stamina, the action is allowed and stamina is set to 0 with clamping.
* Stamina bar indicator is described in the [HUD](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/In-Game-HUD) portion of the UI section.

# Movement Mechanics

## Walking/Running
Walking is activated by using the movement keys (described in [Controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls)). Running is activated using the Run button (described in [Controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls)). 

### Running
* Player builds up speed until they reach 2.3 times player walking speed (over the course of 2 seconds).
* Player loses stamina at a rate of 15% per second while running.
* If player is crouched and activates running, this un-crouches the player.
* Influence of momentum on jumping described in the jumping mechanic below.
* Player cannot run while in the air.

![RunningGraphic](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/c769c9df-661f-48a3-8e74-65ab6a4180e7)

*Matthieu Benedict, 2024, RunningGraphic, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## Jumping
Jumping is performed by using the jump key (described in [Controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls)).

* Jumping instantly uses 20% of the player's stamina.
* Max jump height is 1/3 of the player character's height (roughly 24 inches).
* Jumping is influenced by how long the player holds the jump button in a jump. Tapping the jump button gives 50% jump height, and holding it gives 100% jump height.
* Air time while jumping is between 0.5 seconds for a short jump and 0.7 seconds for a tall jump
* Jumping preserves the momentum of the player character. So the jump distance and direction is determined by the existing direction and speed of the player character going into the jump.
* In the air the player retains a small amount of control. They are able to modify their existing momentum at a rate of 1/5 player walk speed.
* If player is crouching when they jump, this un-crouches them. 

![JumpingGrpahic](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/02707eb4-cf33-4ce1-bc54-44ef076707ed)

*Matthieu Benedict, 2024, JumpingGrpahic, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## Crouching
Crouching is performed by either using the crouch toggle (to toggle your crouch state) or by holding the crouch key to crouch (described in [Controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls)).

* Crouching makes the player enter sneaking mode. This makes enemy detection of them 1/3 of regular enemy detection speed.
* Crouching reduces the player character's height by 1/2 of their height.
* When crouched the player moves at 1/2 of their walking speed.
* If the player jumps or runs when crouched this un-crouches them.

![CrouchGraphic](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/e0028b78-38bc-4548-b07c-194ac21ffb3f)

*Matthieu Benedict, 2024, CrouchGraphic, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

# Combat Mechanics

## Attack
Attacking is performed by pressing the attack button (described in [Controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls)). What the weapon does when pressed, and how much damage it deals depends on the equipped weapon.

* Attacking with a firearm shoots a shot from that firearm
* Attacking with a melee weapon performs a light attack
  * Light attacks with melee weapons cost stamina equivalent to ```(10 * weapon weight (lbs) / 2)%```

![AttackGraphic](https://github.com/gdmbenedict/GDD-Horror-Game/assets/97464794/2cfdf830-5d38-46b7-b55a-abfdd489f3b7)

*Matthieu Benedict, 2024, AttackGraphic, Generated using Dall-E 3.0 through [Bing](https://www.bing.com/images/create)*

## Alternate
Alternate function is performed performed by pressing the alternate button (described in [Controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls)). What the weapon's alternate function does when pressed depends on the equipped weapon.

* For firearms the alternate function generally aims down the firearm's sight
* For melee weapons the alternate function is generally a heavy weapon attack
  * Heavy attacks with melee weapons cost stamina equivalent to ```(25 * weapon weight (lbs) / 2)%```
  * Heavy weapon attacks do 2x the damage of a weapon's light attack
* Some Weapons have non-standard alternate functions like the crowbar being able to open locked boxes

## Reload
Firearms require being loaded to perform their attacks. The reload function is performed by using the reload button (described in [Controls](https://github.com/gdmbenedict/GDD-Horror-Game/wiki/Controls)).