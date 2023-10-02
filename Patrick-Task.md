### Overview
The `PatrickTask` class is responsible for executing the AI logic for the Patrick Boss entity within the game. This class handles the actions that the Patrick Boss executes based on a predetermined sequence and the boss's current hp. The class is designed to be added to an AiTaskComponent, which should be attached to a Demon Boss entity.

### Usage
To utilize `PatrickTask`, execute the following steps:

1. Create an instance of `PatrickTask`.
2. Add it to an `AiTaskComponent` instance that is connected to a Patrick Boss entity.

```java
// Create a Patrick Boss Entity
patrick = MobBossFactory.createPatrickBoss();

// Create an AiTaskComponent instance
AITaskComponent aiTaskComponent = new AITaskComponent();

// Add the PatrickTaskto the AiTaskComponent
aiTaskComponent.addTask(new PatrickTask());

// Add AiTaskComponent to Droid entity
patrick.addComponent(aiTaskComponent);
```

### State Management: `update()` and `changeState(PatrickState state)`
The `update()` and `changeState(PatrickState state)` methods manage the Patrick Boss's states and transitions. These methods toggle between multiple states described by the `PatrickState` enum: [`IDLE`](#IDLE), [`WALK`](#WALK), [`ATTACK`](#ATTACK), [`HURT`](#HURT), [`SPELL`](#SPELL), [`APPEAR`](#APPEAR), and [`DEATH`](#DEATH).

#### State Descriptions

##### IDLE
- **Description**: Default state.
- **Behavior**: Calls the [`rangeAttack()`](#starting-range-attack-rangeattack) method if animation is complete.



##### Constants and variables to be taken into consideration:
```java
private static final float RANGE_MIN_X = 10f;
private static final float RANGE_MAX_X = 18f;
private static final float RANGE_MIN_Y = 1f;
private static final float RANGE_MAX_Y = 6f;
```

Method that calls the event that corresponds with the state:
```java
private void animate() {
    // Check if same animation is being called
    if (prevState.equals(state)) {
        return; // skip rest of function
    }

    switch (state) {
        case IDLE -> owner.getEntity().getEvents().trigger("patrick_idle");
        case WALK -> owner.getEntity().getEvents().trigger("patrick_walk");
        case HURT -> owner.getEntity().getEvents().trigger("patrick_hurt");
        case SPELL -> owner.getEntity().getEvents().trigger("patrick_spell");
        case APPEAR -> owner.getEntity().getEvents().trigger("patrick_death");
        case ATTACK -> owner.getEntity().getEvents().trigger("patrick_attack");
        default -> logger.debug("Patrick animation {state} not found");
    }
    prevState = state;
}
```
NOTE: All the events triggered in this class are captured by event listeners in [PatrickAnimationController](Patrick-Animation-Controller).

### Starting Range Attack: `rangeAttack()`
This method calls [`randomTeleport()`](#randomly-teleporting-patrick-boss-randomteleport) and [`spawnRandProjectile(Vector2 destination, boolean aoe)`](#spawning-random-projectile-spawnrandprojectilevector2-destination-boolean-aoe) methods to perform a teleportation and a range attack.

### Randomly Teleporting Patrick Boss: `randomTeleport()`
This method teleports Patrick Boss to a random location within the [`RANGE_MIN_X`, `RANGE_MAX_X`](#constants-and-variables-to-be-taken-into-consideration) and [`RANGE_MIN_Y`, `RANGE_MAX_Y`](#constants-and-variables-to-be-taken-into-consideration) and by calling [`teleport(Vector2 pos)`](#teleporting-patrick-boss-teleportvector2-pos).

```java
private void randomTeleport() {
    // teleport to random position
    float randomX = MathUtils.random(RANGE_MIN_X, RANGE_MAX_X);
    float randomY = MathUtils.random(RANGE_MIN_Y, RANGE_MAX_Y);
    teleport(new Vector2(randomX, randomY));
}
```

### Teleporting Patrick Boss: `teleport(Vector2 pos)`
This method teleports Patrick boss using a new [`PatrickTeleportTask`](Patrick-Teleport-Task) and passes Patrick Boss and `pos` as a parameters.

```java
private void teleport(Vector2 pos) {
    teleportTask = new PatrickTeleportTask(patrick, pos);
    teleportTask.create(owner);
    teleportTask.start();
    teleportFlag = true;
}
```

### Spawning Random Projectile: `spawnRandProjectile(Vector2 destination, boolean aoe)`
This method spawns a projectile with a random effect 

```java
private void spawnRandProjectile(Vector2 destination, boolean aoe) {
    // spawn random projectile
    Entity projectile = ProjectileFactory.createEffectProjectile(PhysicsLayer.HUMANS, destination, new Vector2(2, 2), getEffect(), aoe);
    projectile.setPosition(patrick.getPosition().x, patrick.getPosition().y);
    projectile.setScale(-1f, 1f);
    ServiceLocator.getEntityService().register(projectile);
    }
```




