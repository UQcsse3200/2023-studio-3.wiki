# Introduction
This task implements the AI for WeaponTower class and is responsible for changing the state of the tower. This includes triggering an event for idle state, detecting an enemy in a straight line, changing the state of the tower to deploying, and then changing back to idle going through stow state when the enemy is killed or there are no more enemies detected. The enemies are detected using the `isTargetVisible()` function and the state of the tower is changed using `updateTowerState()` function

## 

This task is responsible for detecting enemies in a straight path and calling for a firing state to launch projectiles at enemies. All weapon towers must have this task in their `AITaskComponent list`.

Tower states are switched using `updateTowerState` function which assess the current state of the tower and switches if the target is in visible range. The presence of an enemy is detected using `isTargetVisible()` function.

