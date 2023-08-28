This task is responsible for detecting enemies in a straight path and calling for a firing state to launch projectiles at enemies. All weapon towers must have this task in their `AITaskComponent list`.

Tower states are switched using `updateTowerState` function which assess the current state of the tower and switches if the target is in visible range. The presence of an enemy is detected using `isTargetVisible()` function.

