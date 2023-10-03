## Introduction

The NPC Factory is responsible for creating the different mobs on the different planets. This includes the Fireworm, DragonKnight, Wizard, Water slime and Water Queen. 

## Base melee mob function `createMeleeBaseNPC()`

The function `createMeleeBaseNPC()` is responsible to assigning the base components for melee mobs within the game. The components added are: `PhysicsComponent()`, `PhysicsMovementComponent()`, `ColliderComponent()`, `HitboxComponent()`, `TouchAttackComponent()` and `aiComponent`.

```java
AITaskComponent aiComponent =
        new AITaskComponent()
            .addTask(new MobWanderTask(new Vector2(2f, 2f), 2f))
            .addTask(new MobMeleeAttackTask(2, 2f));
    Entity npc =
        new Entity()
            .addComponent(new PhysicsComponent())
            .addComponent(new PhysicsMovementComponent())
            .addComponent(new ColliderComponent())
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.XENO))
            .addComponent(new TouchAttackComponent(PhysicsLayer.HUMANS))
            .addComponent(aiComponent);
    PhysicsUtils.setScaledCollider(npc, 0.3f, 0.5f);
    return npc;
```

## Base range mob function `createRangedBaseNPC()`

The function `createMeleeBaseNPC()` is responsible to assigning the base components for melee mobs within the game. The components added are: `PhysicsComponent()`, `PhysicsMovementComponent()`, `ColliderComponent()`, `HitboxComponent()`, `TouchAttackComponent()` and `aiComponent`.

```java
AITaskComponent aiComponent =
        new AITaskComponent()
            .addTask(new MobWanderTask(new Vector2(2f, 2f), 2f))
            .addTask(new MobRangedAttackTask(2, 2f));
    Entity npc =
        new Entity()
            .addComponent(new PhysicsComponent())
            .addComponent(new PhysicsMovementComponent())
            .addComponent(new ColliderComponent())
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.XENO))
            .addComponent(new TouchAttackComponent(PhysicsLayer.HUMANS))
            .addComponent(aiComponent);
    PhysicsUtils.setScaledCollider(npc, 0.3f, 0.5f);
    return npc;
```