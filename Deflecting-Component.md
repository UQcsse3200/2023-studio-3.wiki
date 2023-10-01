# DeflectingComponent Documentation
## Overview
The `DeflectingComponent` is a component that may be added to any `Entity` type object, and _"deflect"_ another incoming entity by reversing its horizontal direction. The deflection occurs upon collision and is mainly used for mob entities to deflect incoming projectiles, changing not only the horizontal movement direction, but also the damage layer of the said projectile. 
> However, its implementation and configuration were flexibly created such that **any entity may implement this feature.** E.g. A wall entity deflecting mobs/mob balls.

## Usage
To use the `DeflectingComponent`, simply initialize the component with the desired target and damaging layers, and maximum deflect amount. Finally, and add it to the specified game entity.

```java
Entity entity = NPCFactory.createMeleeBaseNPC();
int maxDeflectAmount = 10;
DeflectingComponent deflectComponent = new DeflectingComponent(PhysicsLayer.PROJECTILE, PhysicsLayer.TOWER, maxDeflectAmount);
entity.addComponent(deflectComponent);
```

## Configuration
As established, the component was originally made for mob entities deflecting projectiles. However, the design made it suitable for any entity to utilize this component with the right layers and configurations provided.
* `targetLayer`: The incoming target layer to determine if said entity should be deflected. **All other layers will be ignored** for this component's functionality. i.e. if target layer is PhysicsLayer.PROJECTILE, only projectiles will be deflected.
* `dmgLayer`: This reverts the damaging target layer of the deflected entity. i.e. If the value is PhysicsLayer.TOWER, the deflected projectile will now target towers instead of its original target.
* `deflectLimitAmount`: This specifies the **maximum number of deflections** to occur before the indefinite disabling of this component.
> Please note that there are no validation checks for this amount. Thus, if the _amount < 0_ is permitted but the component will simply be indefinitely disabled. 

## Requirements
Projectile needs to be moving at a specified direction with a definite x-value.


## Functionality
Utilises the collisionStart event and add a method to the listener, deflectProj.
Will dispose all the tasks projectile has and add a new traject task.
Resets health every time.
Will keep decrementing the deflect component everytime a collision happens. When it reaches 0 or below, the component will be disabled.

## Best Practices
Any other tasks will be disposed of. That means that if the projectile depends on tasks other than the `TrajectTask` for its full functionality, these will be ignored. However, the projectile's components will still be in full effect after the deflection. Thus, components like `SplitFireWorksComponent` and `RicochetComponent` will still apply here. But if these componets depend on certain configurations, conflicts may occur. Thus, further modifications to these components may be required. 

## Testing


