# SplitMoblings Component Documentation
## Overview
The `SplitMoblings` is a game component that when added to a mob entity created in the `NPCFactory`, splits into multiple mobs. This component adds a method `onDeath` to an existing event listener `dieStart`. Amount of spawned mobs and the respective sizes compared to the original scale may be configured if desired.

At the current time of this documentation (29/09/2023), the target `Entity` will split into multiple water slime mobs, and as such, it is recommended to have this specified component added onto a water slime mob found in the `NPCFactory`.

## Usage
To use the `SplitMoblings` component, simply initialize the component with the desired configuration, and add it to the specified game entity.

```java
Entity mob = NPCFactory.createMeleeBaseNPC();
int amount = 10;
SplitMoblings splitMoblingsComponent = new SplitMoblings(amount);
mob.addComponent(splitMoblingsComponent);
```

