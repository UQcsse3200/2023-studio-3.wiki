## Introduction

The NPC Factory is responsible for creating the different mobs on the different planets. This includes the Fireworm, Necromancer, Skeleton, Wizard, Coat & Water Queen. Special Feature Mobs include WaterSlime, Night Borne, ArcaneArcher, DragonKnight, FireWizard & Wizard. 

Here is the life cycle of an Arcane Archer visualised with a sequence diagram
![image](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/0ae38f0f-2434-4b4e-828d-ab61fa4dc0e9)

UML Diagram:
![NPC](https://github.com/UQcsse3200/2023-studio-3/assets/88090962/b8139c31-211d-460b-8299-140529832f4d)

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

Animations for Fireworm:
![Attack](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/0bd9728b-8f8c-492d-a4b4-e9946be52f52)
![Walk](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/1ab2f041-bdc5-49b4-8b32-787a20082297)
![Death](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/f6cf9c5d-6aa6-4138-b46b-901d75176039)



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

Animations for Wizard:
![Attack2](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/ce8a8e77-57b3-4aed-9c1a-cbfcabd9e2f1)
![Run](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/428cccdc-eabc-4567-afe7-fab45c889c58)
![Death](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/dc4a7a6c-503d-4eb4-9a13-5bb05e2b7222)

## Creating Coat `createCoat()`
This function will build upon the `createMeleeBaseNPC()` function and adds the specific animation 
```java
  public static Entity createCoat(int health) {
    Entity coat = createBaseNPC();
    ArrayList<Currency> drops = new ArrayList<>();

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/mobs/coat.atlas", TextureAtlas.class));
    animator.addAnimation("coat_run", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("coat_attack", 0.1f);
    animator.addAnimation("coat_death", 0.1f);
    animator.addAnimation("default", 0.1f);

    AITaskComponent aiTaskComponent = new AITaskComponent()
            .addTask(new MobTask(MobType.COAT));

    coat
            .addComponent(new CombatStatsComponent(health, 0, drops))
            .addComponent(animator)
            .addComponent(new CoatAnimationController())
            .addComponent(aiTaskComponent);

    coat.getComponent(HitboxComponent.class).setAsBoxAligned(new Vector2(.3f, .5f), PhysicsComponent.AlignX.RIGHT, PhysicsComponent.AlignY.BOTTOM);
    coat.getComponent(AnimationRenderComponent.class).scaleEntity();

    return coat;
  }
```
![Fullmain](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/708d24dc-a5c0-40d1-a6a2-bb31b6061cdb)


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

Animations for Water Queen:

![03_surf](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/dcc5259d-e1db-4bce-8ee0-620b6802ece9)
![08_2_atk](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/7c14e7e4-1de2-4de1-b991-9dd8e71fc554)
![14_death](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/042f98d1-1cdd-4042-bc66-54b9f5f446ce)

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

Animations for Skeletons:

![Skeleton enemy](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/0ef87aca-4044-41f6-bf33-4ad9362458ee)



## Creating Necromancer `createNecromancer()`
This function will build upon the `createBaseNPC()` function and add the specific animation and projectiles. 
```java
public static Entity createNecromancer(int health) {
    Entity necromancer = createBaseNPC();
    ArrayList<Currency> drops = new ArrayList<>();

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/mobs/necromancer.atlas", TextureAtlas.class));
    animator.addAnimation("necromancer_walk", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("necromancer_attack", 0.1f);
    animator.addAnimation("necromancer_death", 0.1f);
    animator.addAnimation(DEFAULT, 0.1f);

    AITaskComponent aiTaskComponent = new AITaskComponent()
            .addTask(new MobTask(MobType.NECROMANCER));

    necromancer
            .addComponent(new CombatStatsComponent(health, 0, drops))
            .addComponent(animator)
            .addComponent(new NecromancerAnimationController())
            .addComponent(aiTaskComponent);

    necromancer.getComponent(HitboxComponent.class).setAsBoxAligned(new Vector2(.3f, .5f), PhysicsComponent.AlignX.RIGHT, PhysicsComponent.AlignY.BOTTOM);
    necromancer.getComponent(AnimationRenderComponent.class).scaleEntity();

    return necromancer;
}
```
![Necromancer_creativekind-Sheet](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/6832bae3-fddb-4f37-9e4c-5bf9c864b048)


# Special Feature Mobs
## Creating NightBorne `createNightBorne()`
This function will build upon the `createBaseNPC()` function and adds the specific animation and projectiles. NightBornes are able to split into multiple night bornes using `createSplittingNightBorne`.
```java
public static Entity createNightBorne(int health) {
    Entity nightBorne = createBaseNPC();
    ArrayList<Currency> drops = new ArrayList<>();

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/mobs/night_borne.atlas", TextureAtlas.class));
    animator.addAnimation("night_borne_run", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("night_borne_attack", 0.1f);
    animator.addAnimation("night_borne_death", 0.1f);
    animator.addAnimation(DEFAULT, 0.1f);

    AITaskComponent aiTaskComponent = new AITaskComponent()
            .addTask(new MobTask(MobType.NIGHT_BORNE));

    nightBorne
            .addComponent(new CombatStatsComponent(health, 0, drops))
            .addComponent(animator)
            .addComponent(new NightBorneAnimationController())
            .addComponent(aiTaskComponent);

    nightBorne.getComponent(HitboxComponent.class).setAsBoxAligned(new Vector2(.3f, .5f), PhysicsComponent.AlignX.RIGHT, PhysicsComponent.AlignY.BOTTOM);
    nightBorne.getComponent(AnimationRenderComponent.class).scaleEntity();

    return nightBorne;
  }

public static Entity createSplittingNightBorne(int health) {
    return createNightBorne(health).addComponent(new SplitMoblings(MobType.NIGHT_BORNE, 7, 0.5f));
  }
```
![NightBorne](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/981572eb-f86b-41df-9250-6052a7dabb63)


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

Animations for Water Slime:
![slime-move-0](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/4fbc7f4b-db81-4d63-b322-8e97788c5ed6)
![slime-move-1](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/b32cfe65-97c5-4f55-9ba9-98850bca79ac)
![slime-move-2](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/181a923b-5976-4a6a-9b3f-209428d7cbc0)
![slime-move-3](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/44daa01a-31d2-40ff-8529-6f5bc9c4dd41)
![slime-die-0](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/baf49bb1-1730-4467-a559-a51a9d34d05d)
![slime-die-1](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/e83573fb-cfee-408a-95d3-068a63a09446)
![slime-die-2](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/ee7120c1-62c8-405a-a041-7f4531532a56)

## Creating Dodging Arcane Archer `createDodgingArcaneArcher()`
Arcane Archer is able to dodge incoming projectiles by moving up or down the map. 
```java
  public static Entity createArcaneArcher(int health) {
    Entity coat = createBaseNPC();
    ArrayList<Currency> drops = new ArrayList<>();

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/mobs/arcane_archer.atlas", TextureAtlas.class));
    animator.addAnimation("arcane_archer_run", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("arcane_archer_attack", 0.1f);
    animator.addAnimation("arcane_archer_death", 0.1f);
    animator.addAnimation("arcane_archer_dodge", 0.1f);
    animator.addAnimation("default", 0.1f);

    AITaskComponent aiTaskComponent = new AITaskComponent()
            .addTask(new MobTask(MobType.ARCANE_ARCHER));

    coat
            .addComponent(new CombatStatsComponent(health, 0, drops))
            .addComponent(animator)
            .addComponent(new ArcaneArcherAnimationController())
            .addComponent(aiTaskComponent);

    coat.getComponent(HitboxComponent.class).setAsBoxAligned(new Vector2(.3f, .5f), PhysicsComponent.AlignX.RIGHT, PhysicsComponent.AlignY.BOTTOM);
    coat.getComponent(AnimationRenderComponent.class).scaleEntity();

    return coat;
  }

  public static Entity createDodgingArcaneArcher(int health) {
    Entity dodgeKnight = createArcaneArcher(health);

    dodgeKnight.addComponent(new DodgingComponent(PhysicsLayer.PROJECTILE, 0.25f));
    // dodgeKnight.getComponent(AITaskComponent.class).addTask(new MobDodgeTask(new Vector2(2f, 2f), 2f, 5));
    dodgeKnight.getComponent(AITaskComponent.class).
    addTask(new MobDodgeTask(MobType.DRAGON_KNIGHT, 5));
    PhysicsUtils.setScaledCollider(dodgeKnight, 0.3f, 0.7f);
    dodgeKnight.setScale(0.3f, 0.7f);

    return dodgeKnight;
  }
```
Animation for Arcane Archer:
![spritesheet](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/db5b94ad-bce2-4f69-90bf-8c8f320a803d)


## Creating DragonKnight `createDragonKnight()`
This function will build upon the `createMeleeBaseNPC()` function and adds the specific animation. DragonKnight is able to dodge projectiles using `createDodgingDragonKnight()`.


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
Animations for DragonKnight:

![dragon_knight_run](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/a0b138c6-dd9a-43f4-bb59-b49d5b0f5510)
![dragon_knight_attack_1](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/89062d2e-53d3-42a5-b05d-fc57d3d12bcd)
![dragon_knight_death](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/887d38eb-0133-4992-9425-bc08d876e2a3)


## Creating Deflecting FireWizard `createFirewizard()`
Deflecting FireWizard is one of the special feature mobs of the fire planet. 

```java
public static Entity createFirewizard(int health) {
    Entity Firewizard = createBaseNPC();
    ArrayList<Currency> drops = new ArrayList<>();

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/mobs/firewizard.atlas", TextureAtlas.class));
    animator.addAnimation("firewizard_move", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("firewizard_attack", 0.1f);
    animator.addAnimation("firewizard_death", 0.1f);
    animator.addAnimation("default", 0.1f);

    AITaskComponent aiTaskComponent = new AITaskComponent()
            .addTask(new MobTask(MobType.FIREWIZARD));

    Firewizard
            .addComponent(new CombatStatsComponent(health, 0, drops))
            .addComponent(animator)
            .addComponent(new FirewizardAnimationController())
            .addComponent(aiTaskComponent);

    Firewizard.getComponent(HitboxComponent.class).setAsBoxAligned(new Vector2(.3f, .5f), PhysicsComponent.AlignX.RIGHT, PhysicsComponent.AlignY.BOTTOM);
    Firewizard.getComponent(AnimationRenderComponent.class).scaleEntity();

    return Firewizard;
  }

public static Entity createDeflectFireWizard(int health) {
    Entity deflectWizard = createFirewizard(health);
    deflectWizard.addComponent(new DeflectingComponent(
            PhysicsLayer.PROJECTILE, PhysicsLayer.TOWER, 10));

    return deflectWizard;
  }
```

Animation for FireWizard:
![Attack](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/3ea0fdd5-0cbe-4287-9333-eb7aa05d4299)
![Death](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/243abdb5-6957-4432-955b-bbeee20c67da)
![Move](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/2d437dad-45f9-4cc3-9c3b-cb8e141f6469)

## Creating Split Rocky `createSplitRocky()`
Split Rocky is one of the special feature mobs of the fire planet. 
```java
  public static Entity createRocky(int health) {
    Entity coat = createBaseNPC();
    ArrayList<Currency> drops = new ArrayList<>();

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/mobs/rocky.atlas", TextureAtlas.class));
    animator.addAnimation("rocky_move", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("rocky_attack", 0.1f);
    animator.addAnimation("night_borne_death", 0.1f);
    animator.addAnimation("default", 0.1f);

    AITaskComponent aiTaskComponent = new AITaskComponent()
            .addTask(new MobTask(MobType.NIGHT_BORNE));

    coat
            .addComponent(new CombatStatsComponent(health, 0, drops))
            .addComponent(animator)
            .addComponent(new RockyAnimationController())
            .addComponent(aiTaskComponent);

    coat.getComponent(HitboxComponent.class).setAsBoxAligned(new Vector2(.3f, .5f), PhysicsComponent.AlignX.RIGHT, PhysicsComponent.AlignY.BOTTOM);
    coat.getComponent(AnimationRenderComponent.class).scaleEntity();

    return coat;
  }
   public static Entity createSplittingRocky(int health) {
    Entity splitRocky = createRocky(health)

            .addComponent(new SplitMoblings(MobType.ROCKY, 7, 0.5f));

    return splitRocky;
  }
```
Animations for Rocky:

![fire_split_move5](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/851d19aa-b9c9-4b32-97f3-ed626a789ffc)
![fire_split_move4](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/377037c3-ca58-48fc-9ca5-fd54f4accc99)
![fire_split_move3](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/d607f9d3-d1bf-410d-baba-422a3b007b46)
![fire_split_move1](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/1a898969-031a-4009-95cf-6aac1c43d50f)

