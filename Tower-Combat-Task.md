# Introduction
This task implements the AI for WeaponTower class and is responsible for changing the state of the tower. This includes triggering an event for idle state, detecting an enemy in a straight line, changing the state of the tower to deploying, and then changing back to idle going through stow state when the enemy is killed or there are no more enemies detected. The enemies are detected using the `isTargetVisible()` function and the state of the tower is changed using `updateTowerState()` function

## Detecting Target `isTargetVisible()`
This method detects obstacles in a straight line from the current given position(`towerPosition` in our case) to last position to check for enemies(`maxRangePosition` for this instance) and returns `True` if an obstacle is detected and `False` otherwise.
This is achieved by using an inbuilt function `physics.raycast()`.

## Changing State of Tower `updateTowerState()`
This function implements a FSM(Finite State Machine) to check and change the current state of tower.

There are 4 possible states that a weaponTower can acquire namely: `*IDLE*`

This task is responsible for detecting enemies in a straight path and calling for a firing state to launch projectiles at enemies. All weapon towers must have this task in their `AITaskComponent list`.

Tower states are switched using `updateTowerState` function which assess the current state of the tower and switches if the target is in visible range. The presence of an enemy is detected using `isTargetVisible()` function.

