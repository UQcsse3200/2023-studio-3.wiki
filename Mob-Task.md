### Overview
The `MobTask` class is responsible for executing the AI logic for all general mob (also known as NPC) entities within the game. This task handles the sequencing for melee and ranged mobs as well as animations for all mobs. Its sequence is based on whether the mob is a melee or ranged mob which dictates its attack method. The class is designed to be added to an AiTaskComponent, which should be attached to all mob entities.

### Usage
To utilize `MobTask`, execute the following steps:

1. Create an instance of `MobTask`.
2. Add it to an `AiTaskComponent` instance that is connected to a NPC entities.

```java
// Create a NPC Entity
skeleton = NPCFactory.createSkeleton();

// Create an AiTaskComponent instance
AITaskComponent aiTaskComponent = new AITaskComponent();

// Add the MobTask to the AiTaskComponent - The MobType must be passed into the class as a param.
aiTaskComponent.addTask(new MobTask(MobType.SKELETON));

// Add AiTaskComponent to Droid entity
skeleton.addComponent(aiTaskComponent);
```