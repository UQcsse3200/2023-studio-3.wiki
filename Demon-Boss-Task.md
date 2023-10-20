### Overview
The `DemonBossTask` class is responsible for executing the AI logic for the Demon Boss entity within the game. This class handles the actions that the Demon Boss executes. The class is designed to be added to an AiTaskComponent, which should be attached to a Demon Boss entity.

### Usage
To utilize `DemonBossTask`, execute the following steps:

1. Create an instance of `DemonBossTask`.
2. Add it to an `AiTaskComponent` instance that is connected to a Demon Boss entity.

```java
// Create a Demon Boss Entity
demon = MobBossFactory.createDemonBoss();

// Create an AiTaskComponent instance
AITaskComponent aiTaskComponent = new AITaskComponent();

// Add the DemonBossTask to the AiTaskComponent
aiTaskComponent.addTask(new DemonBossTask());

// Add AiTaskComponent to Droid entity
demon.addComponent(aiTaskComponent);
```

![IMG_0075](https://github.com/UQcsse3200/2023-studio-3/assets/86044792/725f0e09-3260-4a7d-aa5f-4fc48bc8cf5f)
### State Management: `update()` and `changeState(DemonState state)`
The `update()` and `changeState(DemonState state)` methods manage the Demon Boss's states and transitions. These methods toggle between multiple states described by the `DemonState` enum: [`TRANSFORM`](#TRANSFORM), [`IDLE`](#IDLE), [`SMASH`](#SMASH), [`BREATH`](#BREATH), [`CLEAVE`](#CLEAVE), [`TAKE_HIT`](#TAKE_HIT), [`CAST`](#CAST), [`WALK`](#WALK), and [`DEATH`](#DEATH).

#### State Descriptions

##### TRANSFORM
- **Description**: Starting state, where the Demon Boss comes into existence on the screen. 
- **Behavior**: Triggers the starting transform animation.
- **Transition**: After the starting animation is finished, it will automatically change to the [`IDLE`](#IDLE) state, but if health drops to 0 before the transformation is complete then it'll transition to the [`DEATH`](#DEATH) state.

##### IDLE
- **Description**: Default state, initiates the [`jump(Vector2 finalPos)`](#Changing-Positions-jumpVector2-finalPos) method.
- **Behavior**: Moves the Demon Boss to a new position 3 units away from the current position.
- **Transition**: Changes state to [`SMASH`](#SMASH). 

##### SMASH
- **Description**: Demon Boss landing onto an area and dealing damage to the surrounding area.
- **Behavior**: All human entities within the [`SMASH_RADIUS`](#Constants-and-Variables-to-be-taken-into-consideration) will receive [`SMASH_DAMAGE`](#Constants-and-Variables-to-be-taken-into-consideration) from using [`jumpComplete()`](#Verifying-whether-jump-sequence-is-completed-jumpComplete) method. 
- **Transition**: Calls either the [`fireBreath()`](#Starting-Fire-Breath-State-fireBreath) or the [`cleave()`](#Starting-Cleave-State-cleave) method for transition. Changes to [`BREATH`](#BREATH) state if there aren't any human entities nearby. Otherwise, it will transition to the [`CLEAVE`](#CLEAVE) state.

##### BREATH
- **Description**: Demon Boss breaths fireballs towards the human entities.
- **Behavior**: Launches an given amount of projectiles with a given effect at the human entities.
- **Transition**: Transitions to [`IDLE`](#IDLE) once sequence is complete.

##### CLEAVE
- **Description**: Demon Boss attacks the nearest human entity (target).
- **Behavior**: Deals [`CLEAVE_DAMAGE`](#Constants-and-Variables-to-be-taken-into-consideration) to the target.
- **Transition**: Transitions to [`IDLE`](#IDLE) once sequence is complete.

##### TAKE_HIT
- **Description**: This state is activated when health drops to half or lower.
- **Behavior**: When Demon Boss's health drops to half, a different animation will be played and [`halfHealth()`](#healing--halfhealth) is called to activate [`CAST`](#CAST) state afterwards.
- **Transition**: Transitions to [`CAST`](#CAST) once animation is complete.

##### CAST
- **Description**: When Demon Boss's health drops to half it starts healing by [`HEALTH_TO_ADD`](#Constants-and-Variables-to-be-taken-into-consideration) every [`HEAL_TIMES`](#Constants-and-Variables-to-be-taken-into-consideration) seconds.
- **Behavior**: Demon Boss's health will increase by [`HEALTH_TO_ADD`](#Constants-and-Variables-to-be-taken-into-consideration) every [`HEAL_TIMES`](#Constants-and-Variables-to-be-taken-into-consideration) seconds.
- **Transition**: Transitions to [`IDLE`](#IDLE) once sequence is complete.

##### WALK
- **Description**: The walking state with animation.
- **Behavior**: Triggers [`WALK`](#WALK).
  
##### DEATH
- **Description**: This state is activated when the Demon Boss's health drops to zero.
- **Behavior**: Flags Demon Boss for deletion once the death animation is finished and spawns [Slimey Boy](Mob-Boss-Factory#slimey-boy).

##### Constants and variables to be taken into consideration:
```java
private static final int SMASH_DAMAGE = 30;
private static final int SMASH_RADIUS = 3;
private static final int CLEAVE_DAMAGE = 50;
private static final int HEALTH_TO_ADD = 10;
private static final int HEAL_TIMES = 10;

private int numBalls = 3; // numbers of projectiles to be fired
private boolean aoe = true; // effect the projectile will apply
private ProjectileEffects effect = ProjectileEffects.BURN; // whether the effect will be applied in a radius or not
```

Method that calls the event that corresponds with the state:
```java
private void animate() {
    // Check if same animation is being called
    if (prevState.equals(state)) {
        return; // skip rest of function
    }

    switch (state) {
        case CAST -> demon.getEvents().trigger("demon_cast_spell");
        case IDLE -> demon.getEvents().trigger("demon_idle");
        case WALK -> demon.getEvents().trigger("demon_walk");
        case DEATH -> demon.getEvents().trigger("demon_death");
        case BREATH -> demon.getEvents().trigger("demon_fire_breath");
        case SMASH -> demon.getEvents().trigger("demon_smash");
        case CLEAVE -> demon.getEvents().trigger("demon_cleave");
        case TAKE_HIT -> demon.getEvents().trigger("demon_take_hit");
        case TRANSFORM -> demon.getEvents().trigger("transform");
        default -> logger.debug("Demon animation {state} not found");
    }
    prevState = state;
}
```
NOTE: All the events triggered in this class are captured by event listeners in [DemonAnimationController](Demon-Animation-Controller).

### Changing Positions: `jump(Vector2 finalPos)`
This method takes a parameter that uses the value returned by [`getJumpPos()`](#Selecting-New-Position-getJumpPos). This method moves the Demon Boss from the original position to a new position specified by the param with a new MovementTask(). [`jump(Vector2 finalPos)`](#Changing-Positions-jumpVector2-finalPos) also triggers the relevant sound events and switches the state to [`SMASH`](#SMASH). 

```java
jumpTask = new MovementTask(finalPos);
jumpTask.create(owner);
jumpTask.start();
```

### Selecting New Position: `getJumpPos()`
This method returns a value of type Vector2 for the [`jump(Vector2 finalPos)`](#Changing-Positions-jumpVector2-finalPos) to use. [`getJumpPos()`](#Selecting-New-Position-getJumpPos) returns a valid position 3 units away from the current position.

```java
private Vector2 currentPos;
currentPos = demon.getPosition();
```

### Verifying Whether Jump Sequence is Completed: `jumpComplete()`
This method checks whether the Demon Boss has completed the jump i.e. moved from the current position to the [`finalPos`](#Changing-Positions-jumpVector2-finalPos) and stops the [`jumpTask`](#Changing-Positions-jumpVector2-finalPos). It also deals AOE damage to the surrounding Human Entities by using the [`applyAoeDamage(Array<Entity> targets, int damage)`](#appling-aoe-damage-to-targets-applyaoedamagearrayentity-targets-int-damage) and [`getNearbyHumans(int radius)`](#returning-list-of-nearby-humans-getnearbyhumansint-radius) methods.

```java
applyAoeDamage(getNearbyHumans(SMASH_RADIUS), SMASH_DAMAGE);
```

### Appling AOE damage to targets: `applyAoeDamage(Array<Entity> targets, int damage)`
This method applies [`SMASH_DAMAGE`](#Constants-and-Variables-to-be-taken-into-consideration) to all the targets provided by [`getNearbyHumans(int radius)`](#returning-list-of-nearby-humans-getnearbyhumansint-radius).

### Returning List of Nearby Humans: `getNearbyHumans(int radius)`
This method returns a list of nearby entities with PhysicsLayer.HUMAN. Using existing functionality from the system, the method filters through the nearby entities to get a list of entities with the PhysicsLayer of HUMAN. 

```java
Array<Entity> nearbyEntities = ServiceLocator.getEntityService().getNearbyEntities(demon, radius);
Array<Entity> nearbyHumans = new Array<>();
// iterate through nearby entities checking if they have desired properties
for (int i = 0; i < nearbyEntities.size; i++) {
    Entity targetEntity = nearbyEntities.get(i);
    HitboxComponent targetHitbox = targetEntity.getComponent(HitboxComponent.class);
    if (targetHitbox == null) {
        break;
    }

    // check target layer
    if (!PhysicsLayer.contains(PhysicsLayer.HUMANS, targetHitbox.
            getLayer())) {
        break;
    }
    nearbyHumans.add(targetEntity);
}
return nearbyHumans;
```

### Starting Fire Breath State: `fireBreath()`
This method changes the state to [`BREATH`](#BREATH) and handles the fire breath attack. This method creates projectiles based on the values specified by the following variables: [`effect`](#Constants-and-Variables-to-be-taken-into-consideration), [`aoe`](#Constants-and-Variables-to-be-taken-into-consideration) and [`numBalls`](#Constants-and-Variables-to-be-taken-into-consideration). Using [`changeBreathAttack(int numBalls, ProjectileEffects effect, boolean aoe)`](#changing-fire-breath-variables-changebreathattackint-numballs-projectileeffects-effect-boolean-aoe), these variables can also be changed for [`fireBreath()`](#Starting-Fire-Breath-State-fireBreath) to create the desired outcome. [`fireBreath()`](#Starting-Fire-Breath-State-fireBreath)

### Changing Fire Breath Variables: `changeBreathAttack(int numBalls, ProjectileEffects effect, boolean aoe)`
This method is for changing the fire breath variables: [`effect`](#Constants-and-Variables-to-be-taken-into-consideration), [`aoe`](#Constants-and-Variables-to-be-taken-into-consideration) and [`numBalls`](#Constants-and-Variables-to-be-taken-into-consideration).

### Starting Cleave State: `cleave()`
This method changes the state to [`CLEAVE`](#CLEAVE) and handles the cleave attack. This method will only be called if there is a HUMAN target near the Demon Boss. Using existing functionality from the system, this method get the closest entity with the PhysicsLayer of HUMAN and deals [`CLEAVE_DAMAGE`](#Constants-and-Variables-to-be-taken-into-consideration) to that target.

```java
Entity target = ServiceLocator.getEntityService().getClosestEntityOfLayer(demon, PhysicsLayer.HUMANS);
```

### Healing:  `halfHealth()`
This method changes the state to [`CAST`](#CAST) and starts healing the Demon Boss. It is called when health drops below half. The Demon Boss's health increases by [`HEALTH_TO_ADD`](#Constants-and-Variables-to-be-taken-into-consideration) every [`HEAL_TIMES`](#Constants-and-Variables-to-be-taken-into-consideration) seconds.