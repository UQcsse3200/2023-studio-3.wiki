## Introduction

The NPC Factory is responsible for creating the different mobs on the different planets. This includes the Fireworm, DragonKnight, Skeleton, Wizard, Water slime and Water Queen. 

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

## Creating Fireworm `createFireworm()`
This function will build upon the `createRangedBaseNPC()` function and adds the specific animation and projectiles. Fireworm is able to shoot projectiles towards the towers.
```java
Entity fireWorm = createRangedBaseNPC();
    BaseEnemyConfig config = configs.xenoGrunt;
    ArrayList<Melee> melee = new ArrayList<>(Arrays.asList(PredefinedWeapons.sword, PredefinedWeapons.kick));
    // tester projectiles
    ArrayList<ProjectileConfig> projectiles = new ArrayList<>(Arrays.asList(PredefinedWeapons.fireBall, PredefinedWeapons.frostBall));
    ArrayList<Currency> drops = new ArrayList<>();
fireWorm
            .addComponent(new CombatStatsComponent(config.fullHeath, config.baseAttack, drops, melee, projectiles))
            .addComponent(animator)
            .addComponent(new FireWormAnimationController());
```

Image for Fireworm:

## Creating DragonKnight `createDragonKnight()`
This function will build upon the `createMeleeBaseNPC()` function and adds the specific animation and projectiles. DragonKnight is able to dodge projectiles using `createDodgingDragonKnight()`.

```java
Entity dragonKnight = createMeleeBaseNPC();
    BaseEnemyConfig config = configs.xenoGrunt;
    ArrayList<Melee> melee = new ArrayList<>(Arrays.asList(PredefinedWeapons.sword, PredefinedWeapons.kick));
    // tester projectiles
    ArrayList<ProjectileConfig> projectiles = new ArrayList<>(Arrays.asList(PredefinedWeapons.fireBall, PredefinedWeapons.frostBall));
    ArrayList<Currency> drops = new ArrayList<>();
dragonKnight
            .addComponent(new CombatStatsComponent(config.fullHeath, config.baseAttack, drops, melee, projectiles))
            .addComponent(animator)
            .addComponent(new DragonKnightAnimationController());

public static Entity createDodgingDragonKnight() {
    Entity fireWorm = createDragonKnight();

    fireWorm.addComponent(new DodgingComponent(PhysicsLayer.PROJECTILE, 0.25f));
   fireWorm.getComponent(AITaskComponent.class).addTask(new MobDodgeTask(new Vector2(2f, 2f), 2f, 5));

    return fireWorm;
  }
```
Image for DragonKnight:

## Creating WaterSlime `createBaseWaterSlime()`
This function will build upon the `createMeleeBaseNPC()` function and adds the specific animation and projectiles. Water slimes are able to split once dead using `createSplittingWaterSlimes()`.

```java
Entity waterSlime = createMeleeBaseNPC();
    BaseEnemyConfig config = configs.xenoGrunt;
    ArrayList<Melee> melee = new ArrayList<>(Arrays.asList(PredefinedWeapons.sword, PredefinedWeapons.kick));
    // tester projectiles
    ArrayList<ProjectileConfig> projectiles = new ArrayList<>(Arrays.asList(PredefinedWeapons.fireBall, PredefinedWeapons.frostBall));
    ArrayList<Currency> drops = new ArrayList<>();
waterSlime
            .addComponent(new CombatStatsComponent(config.fullHeath, config.baseAttack, drops, melee, projectiles))
            .addComponent(animator)
            .addComponent(new WaterSlimeAnimationController());

public static Entity createSplittingWaterSlime() {
    Entity splitWaterSlime = createBaseWaterSlime()

        .addComponent(new SplitMoblings(7, 0.5f));
        
    return splitWaterSlime;
  }
```

Image for Water Slime:


## Creating WaterQueen `createWaterQueen()`
This function will build upon the `createRangedBaseNPC()` function and adds the specific animation and projectiles. Water Queens are able to shoot towards the towers.
```java
Entity WaterQueen = createRangedBaseNPC();
    BaseEnemyConfig config = configs.xenoGrunt;
    ArrayList<Melee> melee = new ArrayList<>(Arrays.asList(PredefinedWeapons.sword, PredefinedWeapons.kick));
    // tester projectiles
    ArrayList<ProjectileConfig> projectiles = new ArrayList<>(Arrays.asList(PredefinedWeapons.fireBall, PredefinedWeapons.frostBall));
    ArrayList<Currency> drops = new ArrayList<>();
WaterQueen
            .addComponent(new CombatStatsComponent(config.fullHeath, config.baseAttack, drops, melee, projectiles))
            .addComponent(animator)
            .addComponent(new WaterQueenAnimationController());
```

Image for Water Queen:

## Creating Skeleton `createSkeleton()`
This function will build upon the `createMeleeBaseNPC()` function and adds the specific animation and projectiles. Skeletons are able to do close range attack damage.

```java
Entity skeleton = createMeleeBaseNPC();
    BaseEnemyConfig config = configs.xenoGrunt;
    ArrayList<Melee> melee = new ArrayList<>(Arrays.asList(PredefinedWeapons.sword, PredefinedWeapons.kick));
    // tester projectiles
    ArrayList<ProjectileConfig> projectiles = new ArrayList<>(Arrays.asList(PredefinedWeapons.fireBall, PredefinedWeapons.frostBall));
    ArrayList<Currency> drops = new ArrayList<>();
skeleton
            .addComponent(new CombatStatsComponent(config.fullHeath, config.baseAttack, drops, melee, projectiles))
            .addComponent(animator)
            .addComponent(new SkeletonAnimationController());
```

Image for Skeletons:

## Creating Wizard `createWizard()`
This function will build upon the `createRangedBaseNPC()` function and adds the specific animation and projectiles. Wizards are able to deflect projectiles using `createDeflectingWizard`.

```java
Entity wizard = createRangedBaseNPC();
    BaseEnemyConfig config = configs.xenoGrunt;
    ArrayList<Melee> melee = new ArrayList<>(Arrays.asList(PredefinedWeapons.sword, PredefinedWeapons.kick));
    // tester projectiles
    ArrayList<ProjectileConfig> projectiles = new ArrayList<>(Arrays.asList(PredefinedWeapons.fireBall, PredefinedWeapons.frostBall));
    ArrayList<Currency> drops = new ArrayList<>();
wizard
            .addComponent(new CombatStatsComponent(config.fullHeath, config.baseAttack, drops, melee, projectiles))
            .addComponent(animator)
            .addComponent(new WizardAnimationController());

public static Entity createDeflectWizard() {
    Entity deflectWizard = createWizard();
    deflectWizard.addComponent(new DeflectingComponent(
        PhysicsLayer.PROJECTILE, PhysicsLayer.TOWER, 10));

    return deflectWizard;
  }
```

Image for Wizard:
