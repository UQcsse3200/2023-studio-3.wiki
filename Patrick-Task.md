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

![IMG_0076](https://github.com/UQcsse3200/2023-studio-3/assets/86044792/95ee7053-8d76-479f-a1e8-7d4a38dcb388)

### State Management: `update()` and `changeState(PatrickState state)`
The `update()` and `changeState(PatrickState state)` methods manage the Patrick Boss's states and transitions. These methods toggle between multiple states described by the `PatrickState` enum: [`IDLE`](#IDLE), [`APPEAR`](#APPEAR), [`ATTACK`](#ATTACK), [`WALK`](#WALK), [`HURT`](#HURT), [`SPELL`](#SPELL), and [`DEATH`](#DEATH).

#### State Descriptions

##### IDLE
- **Description**: Default state.
- **Behavior**: Calls the [`rangeAttack()`](#starting-range-attack-rangeattack) method if animation is complete.

##### APPEAR
- **Description**: Patrick Boss appearing.
- **Behavior**: Checks the [`spawnFlag`](#constants-and-variables-to-be-taken-into-consideration), [`meleeFlag`](#constants-and-variables-to-be-taken-into-consideration) and [`rangeFlag`](#constants-and-variables-to-be-taken-into-consideration) in respective order to determine what action to execute. If [`spawnFlag`](#constants-and-variables-to-be-taken-into-consideration) is true and the animation is complete, [`meleeAttack()`](#perform-melee-attack-meleeattack) is called. If [`meleeFlag`](#constants-and-variables-to-be-taken-into-consideration) is true, a sound event is triggered. If [`rangeFlag`](#constants-and-variables-to-be-taken-into-consideration) is true and 3 projectiles have been fired, calls [`meleeAttack()`](#perform-melee-attack-meleeattack). (Note: State check each of the variable one by one and only executes the first one that's true.)
- **Transition**: If [`meleeFlag`](#constants-and-variables-to-be-taken-into-consideration) is true, the state is set to [`ATTACK`](#ATTACK). If [`rangeFlag`](#constants-and-variables-to-be-taken-into-consideration) is true and [`shotsFired`](#constants-and-variables-to-be-taken-into-consideration) is less than 3, the state is set to [`IDLE`](#IDLE).

##### ATTACK
- **Description**: Patrick Boss attacking the nearest human enitity.
- **Behavior**: Checks if the animation is complete. If true, deals [`ATTACK_DAMAGE`](#constants-and-variables-to-be-taken-into-consideration) to the target and teleports Patrick Boss back to [`initialPos`](#constants-and-variables-to-be-taken-into-consideration).

##### WALK
- **Description**: The walking state with animation.
- **Behavior**: Triggers [`WALK`](#WALK).

##### HURT
- **Description**: The hurt state with animation.
- **Behavior**: Triggers [`HURT`](#HURT).

##### SPELL
- **Description**: The spell state with animation.
- **Behavior**: Triggers [`SPELL`](#SPELL).

##### DEATH
- **Description**: The death state.
- **Behavior**: Triggers [`DEATH`](#DEATH).

##### Constants and variables to be taken into consideration:
```java
private static final float RANGE_MIN_X = 10f;
private static final float RANGE_MAX_X = 18f;
private static final float RANGE_MIN_Y = 1f;
private static final float RANGE_MAX_Y = 6f;
private static final int ATTACK_DAMAGE = 100;
private static final int HALF_HEALTH_ATTACKS = 5;

private boolean spawnFlag = false;
private boolean meleeFlag = false;
private boolean rangeFlag = false;

private int shotsFired;
private Vector2 initialPos;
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
This method calls [`randomTeleport()`](#randomly-teleporting-patrick-boss-randomteleport) and [`spawnRandProjectile(Vector2 destination, boolean aoe)`](#spawning-random-projectile-spawnrandprojectilevector2-destination-boolean-aoe) methods to perform a teleportation and a range attack. [`shotsFired`](#constants-and-variables-to-be-taken-into-consideration) is also incremented in this function.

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
This method teleports Patrick boss using a new [`PatrickTeleportTask`](Patrick-Teleport-Task) and passes Patrick Boss and `pos` as parameters.

```java
private void teleport(Vector2 pos) {
    teleportTask = new PatrickTeleportTask(patrick, pos);
    teleportTask.create(owner);
    teleportTask.start();
    teleportFlag = true;
}
```

### Spawning Random Projectile: `spawnRandProjectile(Vector2 destination, boolean aoe)`
This method spawns a projectile with a random effect using [`getEffect()`](#getting-random-effect-geteffect) method.

```java
private void spawnRandProjectile(Vector2 destination, boolean aoe) {
    // spawn random projectile
    Entity projectile = ProjectileFactory.createEffectProjectile(PhysicsLayer.HUMANS, destination, new Vector2(2, 2), getEffect(), aoe);
    projectile.setPosition(patrick.getPosition().x, patrick.getPosition().y);
    projectile.setScale(-1f, 1f);
    ServiceLocator.getEntityService().register(projectile);
    }
```

### Getting Random Effect: `getEffect()`
This method returns a random projectile effect.

### Perform Melee Attack: `meleeAttack()`
This method teleports Patrick Boss to the closest human entity and attacks it. Uses [`teleport(Vector2 pos)`](#teleporting-patrick-boss-teleportvector2-pos) to teleport and the existing code `ServiceLocator.getEntityService().getClosestEntityOfLayer(patrick, PhysicsLayer.HUMANS)` to implement the desired outcome.

```java
private void meleeAttack() {
    initialPos = patrick.getPosition();
    meleeTarget = ServiceLocator.getEntityService().getClosestEntityOfLayer(patrick, PhysicsLayer.HUMANS);
    teleport(meleeTarget.getPosition());
    meleeFlag = true;
}
```

### Half Health Attack: `halfHealth()`
This method fires [`HALF_HEALTH_ATTACKS`](#constants-and-variables-to-be-taken-into-consideration) random projectiles towards the human entities once the Patrick Boss's health drops to half or below. 

```java
private void halfHealth() {
    float startAngle = (float) Math.toRadians(135);
    float endAngle = (float) Math.toRadians(225);
    float angleIncrement = (endAngle - startAngle) / (HALF_HEALTH_ATTACKS - 1);

    for (int i = 0; i < HALF_HEALTH_ATTACKS; i++) {

        // calculate unit vectors for projectiles
        float currentAngle = startAngle + i * angleIncrement;
        float x = MathUtils.cos(currentAngle) * 20;
        float y = MathUtils.sin(currentAngle) * 20;
        Vector2 destination = new Vector2(x, y);
        spawnRandProjectile(destination, true);
    }
    if (shotsFired == HALF_HEALTH_ATTACKS) {
        meleeFlag = true;
    }
}
```