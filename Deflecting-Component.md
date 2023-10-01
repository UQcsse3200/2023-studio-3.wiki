# DeflectingComponent Documentation
## Overview
The `DeflectingComponent` is a component that may be added to any `Entity` type object, and _"deflect"_ another incoming entity by reversing its horizontal direction. The deflection occurs upon collision and is mainly used for mob entities to deflect incoming projectiles, changing not only the horizontal movement direction, but also the damage layer of the said projectile. However, its implementation and configuration were flexibly created such that any entity may implement this feature. E.g. A wall entity deflecting mobs/mob balls.

## Usage
To use the `DeflectingComponent`, simply initialize the component with the desired configuration, and add it to the specified game entity.

```java
Entity entity = NPCFactory.createMeleeBaseNPC();
int maxDeflectAmount = 10;
DeflectingComponent deflectComponent = new DeflectingComponent(
  PhysicsLayer.PROJECTILE, PhysicsLayer.TOWER, maxDeflectAmount);
entity.addComponent(deflectComponent);
```

## Configuration

## Requirements

## Functionality

## Best Practices

## Testing


