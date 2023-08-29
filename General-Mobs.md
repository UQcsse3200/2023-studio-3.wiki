General mobs are a type of NPC entity which traverse across the grid, towards the towers and following set lanes. When they are in a certain range of the towers, they shoot projectiles to try and destroy the towers.

# Mob Base Entity Class
TEXT HERE

## UML Diagram
TEXT/FIGURE HERE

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

# Xeno Grunt Designs and Animations
The [Xeno Grunt](https://pixramen.itch.io/2d-action-platformer-sci-fi-enemy-xeno-grunt) is a basic enemy mobs which spawns in high volume down each lane, capable of shooting at the tower directly in front, or swinging at it once close enough.

This is the first basic mob to be implemented, and as such has a very basic but diverse ability set, which serves as the basis for future mob implementations.


## 
TEXT HERE