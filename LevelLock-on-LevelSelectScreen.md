The **LevelSelectScreen** class in the game is responsible for implementation of level locking mechanism. Level locking mechanism restricts players from accessing levels they haven't reached or unlocked yet.

***

# currentLevel
The value of `currentLevel` is passed as a parameter when an instance of `LevelSelectScreen` is created. This happens in the constructor:

```java
public LevelSelectScreen(GdxGame game, int currentLevel) {
    this.currentLevel = currentLevel;
    // ... rest of the constructor code ...
}
```

When creating an instance of `LevelSelectScreen`, the caller provides the value of `currentLevel`, and it's stored in the instance variable `currentLevel` for that specific `LevelSelectScreen` object. There is no default value set for `currentLevel` within the `LevelSelectScreen` class.

***

# Numbering of Planets
In the game, each level (planet) has a level. But as the game follows an unconventional numbering, i.e. ICE (1) -> DESERT (default i.e. =0) -> LAVA (2). To solve this issue, and make the logic of code easier to understand and implement, the LevelSelectScreen uses a mapToConventional() method

***

Level-locking mechanism is mainly achieved through the use of two main methods: `spawnPlanets` and `spawnPlanetBorders`.

# spawnPlanet()
The `spawnPlanets` method is responsible for rendering planets on the level selection screen. Here's how the mechanism works:
* The method checks the current game state using the `currentLevel` variable. This `currentLevel` is then set as `highestLevelReached` in the method.
* As the game follows an unconventional approach of numbering each level, the method uses `mapToConventional()` to convert it into a more conventional numbering to make it easy for loading correct images.
* The `spawnPlanet` method is invoked for each planet type (ICE, DESERT, LAVA) with specific parameters including their positions, visuals, and associated level numbers.
* Inside the `spawnPlanet` method, the code decides which image to use for each planet based on the `currentLevel` and the planet's level.
* If a player has reached or surpassed a planet's level requirement, the planet is rendered in its colorful, unlocked state.
* If a player hasn't reached a planet's level requirement, the planet is rendered in a black & white state, indicating it's locked. 