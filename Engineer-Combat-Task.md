# Introduction
The EngineerCombatTask implements the entire shooting functionality of Engineers and enables them to detect and attack enemy mobs. It scans for mobs every second and takes a high priority if a mob is detected. It is ran by the [HumanWanderTask](Human-Wander-Task) and works in coordination with [HumanWaitTask](Human-Wait-Task) and [HumanMovementTask](Human-Movement-Task) to give the Engineers a fighting chance as a last straw against enemies. Responsibilities of this task include switching through multiple Engineer states, playing the required animations and sounds, and spawning Projectiles in the enemy's direction.

## Usage
This task is instantiated by [HumanWanderTask](Human-Wander-Task) through the ```EngineerCombatTask(float maxRange)``` constructor, which takes the maximum shooting range of the Engineer entity as a parameter.

# Task Actions
The following task actions are called based on the game area's current state inside the overridden ```update()``` method, which is handled by the task runner implemented in ```AITaskComponent```.