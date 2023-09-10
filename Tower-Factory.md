## Introduction
Everything that exists in the game is an Entity. Entities on their own cannot do anything as much but act as containers in which components can be added which inevitably gives them their functionality and character.
One of the main entities to be created in the game are Towers. In order to create tower entities and provide them with relevant components, a TowerFactory class has been implemented. The following part of this page explains how everything works in the TowerFactory class.

The following UML diagram provides a hierarchical overview of how `createBaseTower()` and `createWallTower()` methods function in TowerFactory, also showing how different components are inherited from the `createBaseTower()` method.

![Screenshot 2023-08-29 024305](https://github.com/UQcsse3200/2023-studio-3/assets/90083703/99420a2f-d606-4ec4-93fa-217fca4437f7)

## Base Tower function: `createBaseTower()`
The function createBaseTower is in charge of assigning fundamental functional components such as the collider component, hitbox component, and Physics components that are identical for all entities. This function creates a base entity that can be further given special components. All the required components can be added simply by `.addComponent()` method.

An example of adding a `ColliderComponent()` to the `tower` entity.
```java 
Entity tower = new Entity()
    .addComponent(new ColliderComponent());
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

The image used for WeaponTowers/turrets:


![turret_deployed](https://github.com/UQcsse3200/2023-studio-3/assets/90083703/0c1331a8-b4bb-4dc3-8083-27587ed36a91)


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
The png image used for walls:

![wallTower](https://github.com/UQcsse3200/2023-studio-3/assets/90083703/0b46f3f2-93a3-4119-83c3-a8c0ef3f5ed2)

## Further Tower Creation
Using the `createBaseTower` method, further more complex and projectile-specific towers are created. These towers namely, `DroidTower`, `TNTTower`, `FireTower` and `StunTower` each inherit a different game mechanic and have different effects on mobs. While the `DroidTower`, `FireTower` and `StunTower` each have a different projectile, the `TNTTower` is a self-destroying tower that creates a huge AOE effect to mobs in a area. Further information on how the above mentioned towers function can be found below.

## Droid Tower

### Introduction

(TNT Tower)[TNT-Tower]

(Fire Tower)[Fire-Tower]

(Stun Tower)[Stun-Tower]