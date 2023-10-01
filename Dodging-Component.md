# DodgingComponent Documentation
## Overview
The `DodgingComponent` is a component that works cohesively with the `MobDodgeTask` and introduces a dodging mechanism based on the detection of another entity (such as a projectile). Ultimately, it adds a method to an event listener, _dodgeIncomingEntity_, and utilizes game's built-in _raycast mechanism_ to detect another entity. If the entity is detected, the dodge task will trigger this event listener and will change the mob's vertical direction based on its location on the map.

> For simplicity of explanation, the entity detected from now on will be referred to as a projectile since it was its intended functionality but note that the detected entity may be changed based on the target layer initialised.

## Usage
To use this `DodgingComponent`, make sure to add the `MobDodgeTask` to the specified entity before adding the component itself with its desired configurations.
```java
Entity entity = NPCFactory.createMeleeBaseNPC();
DodgingComponent dodgeComponent = new DodgingComponent(PhysicsLayer.PROJECTILE);
entity.getComponent(AITaskComponent.class).addTask(new MobDodgeTask(new Vector(2f, 2f), 2f, 5));
entity.addComponent(dodgeComponent);
```

## Configuration
This component allows flexibility in configuration of the dodging mechanism, with only the detected target layer deemed essential for its initialisation.
* `targetLayer`: The target layer to be detected from the raycast. i.e. PhysicsLayer.PROJECTILE.
* `rangeDetection`: A float value representing the horizontal range where the entity of the `targetLayer` is detected, activating the dodge event. If not specified, it is initialised to be 0.25f.
* `dodgeSpeed`: The vertical speed of the targeted mob entity when dodging the projectile. If not specified, it is initialised to be 1.75f.

## Requirements
1. `MobDodgeTask` to be added to the AITaskComponent with a higher priority level than the other `MobWanderTask`.
2. Although this component utilises the `MobDodgeTask`, the component should still have a `MobWanderTask` with a lower priority level. The direction of this task should have a constant horizontal velocity. 

## Functionality
This component's logic simply detects another target layer within a certain range proximity and moves the entity upwards or downwards by providing a vertical target and velocity. 
This proximity detection is constructed through creating a `Vector2` max range based on the initialised `rangeDetection` variable, and using the `PhysicsService` raycast boolean identifier.
```java
  private boolean isTargetVisible(Vector2 mobPos) {
    Vector2 maxRange = new Vector2(mobPos.x - rangeDetection, mobPos.y);
    // check also the upper and lower boundaries of the mob with the offset y mob
    // detection.
    Vector2 upperYMaxRangePos = new Vector2(mobPos.x - 3, mobPos.y - Y_OFFSET_MOB_DETECTION);
    Vector2 lowerYMaxRangePos = new Vector2(mobPos.x - 3, mobPos.y + Y_OFFSET_MOB_DETECTION);

    // Raycast the upper, middle and lower detection range.
    return physics.raycast(mobPos, maxRange, targetLayer, hit)
        || physics.raycast(mobPos, upperYMaxRangePos, targetLayer, hit)
        || physics.raycast(mobPos, lowerYMaxRangePos, targetLayer, hit);
  }
```
The `mobPos` is a Vector2 value retrieved from the **center position** of the mob entity.

The reason for raycasting based on the `upperYMaxRangePos` and the `lowerYMaxRangePos` is to accomodate for the collider sizes of the mob and projectile entity with respect to the raycast. If this is not accomplished, the raycast from the center position of the mob entity may not be able to detect the projectile entity, **even if the entity ends up colliding with the projectile due to collider sizes.** 

> This Y_OFFSET_MOB_DETECTION for the triple raycasting is initialised to be 0.35f.

The mob's vertical direction of dodge depends on its respective location on the map. If the mob is at the upper half quadrant, the mob will dodge downwards.
```java
setVerticalAngleDirection(mobPos.y > 3.5 ? mobPos.y - 15 : mobPos.y + 15);
```

> In the time of writing this documentation, vertical half map size is 3.5. **Please change this accordingly if the map / lane sizes changes.**

> Please note: This _dodging based on map location_ tend to make dodging mobs migrate to the middle of the map. Further extensions of this component could include a random direction identifier, encouraging sporadic dodging mechanisms instead of predictable patterns emerging.

## Best Practices
Map boundaries

## Testing

  


