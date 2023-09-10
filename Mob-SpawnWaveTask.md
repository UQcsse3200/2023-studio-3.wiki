# Introduction
The `SpawnWaveTask` is used to spawn a new wave of mobs at a set spawning interval. It tracks the time since the last wave was spawned, and if this exceeds the set `endTime`, then a new wave is spawned. This then triggers more general mobs to spawn.

## ForestGameArea
The spawning of the mobs was taken care of within the `spawnXenoGrunts()` method in `ForestGameArea`. Minimum and maximum bounds are assigned for mob spawning, which constrain the mob to only spawn in the rightmost map column, however at random y levels. The `RandomUtils` class is utilised to accomplish this. Each mob is randomly assigned to a `GridPoint`, where the entity spawns at the beginning of the game.

## Usage
Currently the `SpawnWaveTask` is linked to the player entity, as shown below, however this will need to be changed as it is anticipated that the player will be removed from the game. The task takes no positional arguments.

```java
Entity player = createPlayer();
AITaskComponent ai= new AITaskComponent();
player.addComponent(ai);
player.getComponent(AITaskComponent.class).addTask(new SpawnWaveTask());
```

## Testing