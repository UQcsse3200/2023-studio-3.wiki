# Introduction
This component is responsible for responding to animation triggers ran by the `TowerCombatTask` by choosing the appropriate animation for the tower, as well as playing the respective sounds for each tower animation. The animations are ran by an `AnimationRenderComponent` present in the class, through its `startAnimation` method, which takes the animation name as an input argument, i.e. `startAnimation(name)`

The sound is played by the `ServiceLocator` class, which retrieves the sound through:

`ServiceLocator.getResourceService().getAsset([PATH-TO-AUDIO-FILE], Sound.class)`


## Initializer: `create()`
This method configures the `AnimationRenderComponent animator` variable to refer to the `AnimationRenderComponent` present in the same entity as this component, by running ```java animator = this.entity.getComponent(AnimationRenderComponent.class);``` It then proceeds to add listeners for the tower's animation triggers as follows:
```java
entity.getEvents().addListener(IDLE, this::animateIdle);
entity.getEvents().addListener(STOW, this::animateStow);
entity.getEvents().addListener(DEPLOY, this::animateDeploy);
entity.getEvents().addListener(FIRING, this::animateFiring);
```


An example of adding a `ColliderComponent()` to the `tower` entity.
```java 
Entity tower = new Entity()
    .addComponent(new ColliderComponent())
```

## Creating a WeaponTower `createWeaponTower()`
This function uses the base entity created by `createBaseTower` function mentioned above and adds the (here add the link to added tasks)`AITaskComponent`, `AnimationRenderComponent` and all other components required by the weaponTower entity.

The AITaskComponent adds a new TowerCombatTask() to the tower entity. The TowerCombatTask changes state of the tower and also triggers events for animations to take place at different states of the tower. The animationRenderComponent is responsible for the idle, stowing, firing and deploying animations. All the configurations required for the animations are mentioned in the `.atlas` file at `images/turret01.atlas`. This is added to the render component which further uses these configs to animate different states of the tower. 
The following code loads assets from the .atlas file and adds the required animations for the weaponTower:
```java 
AnimationRenderComponent animator =
        new AnimationRenderComponent(
                ServiceLocator.getResourceService()
                        .getAsset("images/turret01.atlas", TextureAtlas.class));
animator.addAnimation("idle", 0.3f, Animation.PlayMode.LOOP);
animator.addAnimation("stow", 0.2f, Animation.PlayMode.NORMAL);
animator.addAnimation("deploy", 0.2f, Animation.PlayMode.REVERSED);
animator.addAnimation("firing", 0.25f, Animation.PlayMode.LOOP);
```

The `CombatStatsComponent()` and `CostComponent()` load configs from the `configs.weapon` file. The values assigned in the config files override the already existing values in the `CostComponent()` and `CombatStatsComponent()`. There are 3 files implementing configurations for weaponTower and wallTower. More information on where and how these files work can be found at [Config files](Config-Files) page. To understand working of config files, please refer to [Configuring Entities](Configuring-Entities) page.

Finally, the `AITaskComponent()`, `AnimationRenderComponent()` `CombatStatsComponent()` and `CostComponent()` are added to the base entity created.
For more information about how components work you can refer to the [Components](Components) page.

## Creating a wall `createWallTower`
The **Wall** tower is initialized using `createWallTower` function using the same base entity created using `createBaseTower`. Since the only functionality of wall tower is to obstruct the path of enemies, it does not require an `AnimationComponent` or an `AITaskComponent`. The only components added are mention in the code snippet below. These components follow the same functionality path as in `createWeaponTower`.
```java
wall
        .addComponent(new CombatStatsComponent(config.health, config.baseAttack))
        .addComponent(new CostComponent(config.cost))
        .addComponent(new TextureRenderComponent("images/wall.png"));
```
***

***
