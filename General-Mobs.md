General mobs are a type of NPC entity which traverse across the grid, towards the towers and following set lanes. When they are in a certain range of the towers, they shoot projectiles to try and destroy the towers.

# Mob Base Entity Class
The purpose of the class is to be a base structure for all mobs. It functions as a container for relevant information to all mobs and provides a consistent base to build future specialised mobs from. It holds all enemy stats such as health, speed, base attack, and all abilities including long-range and close-range attacks. It lacks functionality aside from retrieving information of a specific enemy and is only to be used as a base structure, helping to streamline enemy construction.
 
The `BaseEnemyConfig` holds all relevant information to initialise an advanced `CombatStatsComponent` which is responsible for handling combat-related statistics including dealing and taking damage.  

```
BaseEnemyConfig config = configs.specialtyEnemy;
…
….addComponent(new CombatStatsComponent(conifg.fullHealth, config.baseAttack, config.drops, config.getCloseRangeAbilities, config.getLongRangeAbilities)…
```

specialtyEnemy is a predefined enemy type. This has minimal functionality and should only be used to define a Speciality Enemy and not be used as an enemy itself.

## UML Diagram
TEXT/FIGURE HERE

# Xeno Grunt Designs and Animations
The [Xeno Grunt](https://pixramen.itch.io/2d-action-platformer-sci-fi-enemy-xeno-grunt) is a basic enemy mobs which spawns in high volume down each lane, capable of shooting at the tower directly in front, or swinging at it once close enough.

This is the first basic mob to be implemented, and as such has a basic but diverse ability set, which serves as the basis for future general mob implementations.

## Assets & Images
The Xeno Grunt run animations are simple 8 frame loops, read from the xeno-grunt-run.png and xeno-grunt-run-damaged.png by xenoGruntRunning.atlas and xenoGruntRunningDamaged.atlas respectively. The current xeno-grunt-run-damaged.png sprite strip will likely be changed later to match the theme.
![xeno-grunt-run](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/cd1e8d97-03e5-451f-b45c-66d60e41ac29)
![xeno-grunt-run-damaged](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/99b2ba26-6547-4b5d-83b6-f655b80cefde)

Attack animations are read from the xeno-grunt-melee-attack.png and xeno-grunt-range-attack.png by xenoGruntRangedAttack.atlas and xenoGruntMeleeAttack.atlas respectively. These animations operate on different loop lengths, with the first melee attack having a 9 frame loop, the second melee attack having a 6 frame loop, and the ranged attack having a 5 frame loop.
![xeno-grunt-melee-attack](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/742f7260-b37d-42f4-83b5-8b4496dae6ec)
![xeno-grunt-range-attack](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/243f2f00-2319-464c-b5fc-a19cfaf1d5a1)

The death animation is read from xeno-grunt-death.png by xenoGruntDeath.atlas, and has a 5 frame loop. This sprite sheet has been made up from the separate PNGs xeno-grunt-death-falling.png and xeno-grunt-death-grounded.png.
![xeno-grunt-death](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/ec3bb3d3-8797-4741-b67f-1ae937919b81)

## XenoAnimationController Class
The `XenoAnimationController` class listens for the events relating to the Xeno Grunts ability set, and has been set up to play the relevant animation once detected.

# Mob Movement
TEXT HERE

# Mob Interactions with Towers/Projectiles
Later in the development of the game, mobs will shoot projectiles and attack tower entities. To begin to implement this feature, a `ShootTask` class was created, which will store all the relevant information for shooting projectiles. This task is assigned to all NPC entities in the `NPCFactory` class, under the `createBaseNPC()` function. The method detects when the player entity is within range, and is visible to the mob entity, and when it is, the shoot task is initiated. Each time the player moves into this range, the task is initiated. Currently, the implementation of the task can be seen by a print statement in the terminal. Upon integrating with the projectiles and towers, a projectile entity will be seen being shot from the mob towards a particular tower. 

## ShootTask Class
The `ShootTask` class takes in four parameters, target, priority, viewDistance and maxChaseDistance. This is similar to the pre-existing `ChaseTask` class, as the functionality to detect when the task should be actioned is the same here. A description of these parameters is given below:
* `target`: represents the Entity which the projectile will shoot at
* `priority`: is an integer value, -1 if the target is out of range and the task should not be initiated (any positive value for if the target is in range)
* `viewDistance`: is a float value representing the maximum distance from the target at which the shooting can start
* `maxChaseDistance`: is a float value representing the maximum distance from the target while shooting before giving up

The methods defined in this class are outlined as follows:
* `start()`: defines what to do when the task is called (in this instance, print to the terminal)
* `getPriority() -> int`: retrieve the current task priority based on whether the action is currently occurring or not
* `getDistanceToTarget() -> float`: retrieve the current distance between the mob and the target
* `getActivePriority() -> int`: retrieve the current active priority to determine whether the shoot task should continue or stop
* `getInactivePriority() -> int`: retrieve the current inactive priority to determine whether to start the shoot task or to continue not performing the action
* `isTargetVisible() -> bool`: returns True if the target entity is directly visible by the mob and False otherwise

## NPCFactory Class
As noted, the class is added as a task to the `NPCFactory` class, in the `createBaseNPC(Entity target)` method. This creates a `new AIComponent()` and adds the task using `.addTask(new ShootTask(target, 10, 3f, 4f))`. This sets the initial parameters to be the target player entity, the priority to be 10, the viewDistance to be 3 and the maxChaseDistance to be 4.

The `createXenoGrunt()` function in the NPCFactory class is responsible for creating new Xeno Grunt mobs. Currently, the Xeno Grunt is created with the `BaseEnemyConfig` configuration, which holds information about the Xeno Grunt's combat abilities and drops.

