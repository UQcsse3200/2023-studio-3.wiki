# Introduction
The purpose of the `WaveFactory` is to store the different configurations of mobs/waves that will occur during gameplay. Based on the selected level, by the user when they pick a planet, a series of waves will be created and passed to the `WaveClass`. These will then run, as described below.

## Usage
To create a new instance of waves in the game, the following code should be run in `ForestGameArea`. This creates new instances of the waves depending on the chosen level. 

```java
waves = WaveFactory.createWaves();
spawnEntity(waves);
waves.getEvents().addListener("spawnWave", this::spawnMob);
```

### createWaves()
This method is responsible for defining the appropriate inputs to create the waves for a level. When the level begins, it will detect the planet selected and will generate the appropriate waves for the planet.

### createLevel()
The purpose of this method is to construct the levels randomly to ensure a unique experience for every wave. Based on which level is selected in `createWaves()`, different difficulties are constructed relating to each level/planet:
* 1 -> easy, water planet, 5 waves, start wave of 5, final wave of 9 mobs and 1 boss
* 2 -> medium, magic planet, 10 waves, start wave of 6, final wave of 15 mobs and 2 bosses
* 3 -> hard, fire planet, 15 waves, start wave of 8 mobs, final wave of 22 mobs and 3 bosses

As the difficulty increases the following occurs:
* The health increment increases 
* The number of mobs increases 
* The number of waves increases

On every 5th wave a boss is included such as 5th wave -> 1 boss, 10th wave -> 2 bosses and 15th wave -> 3 bosses. 
For each of the levels it has been predefined a type as mentioned above such as water, magic or fiery, this is to group the type of mobs that spawn. The only shared mobs among each planet are the xenos. Depending on the defined level, the waves will be constructed of two different types of mobs selected from a predefined set of mobs so the aesthetic matches the planet.

