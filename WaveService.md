# Introduction
The `WaveService` class is used to manage the number of mobs in a particular wave and determines when the level has been completed. It works in conjunction with the `WaveTask` class.

# Usage
When a new `WaveTask` is created, the `WaveService` is automatically running alongside it. No additional calls of the class are required.

## setEnemyCount()
The method takes an `int` value, which represents the number of mobs in the wave. When the class is initialised, the count is set to 0. In `WaveTask`, the number of enemies is set to be the size of the current wave.

## getEnemyCount()
This method returns the number of enemies currently alive.

## updateEnemyCount()
When an enemy is killed and disposed of, this method is called and decrements the number of mobs. It also links to the UI Display which shows the user the number of mobs remaining in the current wave. This can be seen in the Sequence Diagram below.
![Decrementing Mob Counter](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/455970b3-0a29-4fbe-ad16-058120b34566)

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

## setSpawnDelay()
This method takes an `int` representing the number of seconds to delay spawning mobs between the end of one wave and the start of another.

## getSpawnDelay()
This method returns an `int` representing the spawn delay, in seconds, between each level where the mobs spawn. It was decided to have this as a service member as it may be useful to have accessible for UI elements or settings etc. May be depreciated in future if better implemented elsewhere.

## getDisplay()
Used for adding this instance of UIElementsDisplay to the mainGameScreen. This is needed as update is performed for this instance of the display.

## toggleGamePause()
Toggles whether the game is paused or not, to keep track of how long the game is paused. When unpaused, offsets the NextWaveTime by however long the game has been paused.

## totalMobs()
Retrieve the total number of mobs for the entire level.

