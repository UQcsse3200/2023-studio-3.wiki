# Introduction
The `WaveService` class is used to manage the number of mobs in a particular wave and determines when the level has been completed. It works in conjunction with the `WaveTask` class.

# Usage
When a new `WaveTask` is created, the `WaveService` is automatically running alongside it. No additional calls of the class are required.

## setEnemyCount()
The method takes an `int` value, which represents the number of mobs in the wave. When the class is initialised, the count is set to 0. In `WaveTask`, the number of enemies is set to be the size of the current wave.

## getEnemyCount()
This method returns the number of enemies currently alive.

## updateEnemyCount()
When an enemy is killed and disposed of, this method is called and decrements the number of mobs. 

## setLevelCompleted()
This method sets a `boolean` value, `levelCompleted` to be true. This is called in `WaveTask` when the number of mobs is 0 and the wave index has reached the number of waves (i.e. there are no more waves to be spawned).

## isLevelCompleted()
Returns true if the level has been completed, or false if there are still mobs or waves remaining.

## getWaveCount()
Returns an `int` representing the current wave number.

## setWaveCount()
This method takes an `int` and is used to set the current wave number in the service so that it can be accessed from elsewhere in elements such as UI.

## getNextWaveTime()
This method returns a `long` timestamp of when the next mobs will spawn for the player. This will return a new value at the start of each wave and remain the same throughout the wave.

## setNextWaveTime()
This method takes a `long` and sets the timestamp for when the next wave will be.