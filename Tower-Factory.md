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
Furthermore complex and unique towers are created using the `createBaseTower` method. All the newly made towers will have the same component structure but will differ in component values and have different properties.

## Droid Tower

The Droid Tower also called the slow shooting tower, fires slow projectiles. This tower, along with all the other towers contains the AITaskComponent which adds the DroidCombatTask. The DroidCombatTask performs in a similar fashion to the (Tower Combat Task)[Tower-Combat-Task], the only differences being different animation trigger phrases and different states in the finite state machine. Rest all functions in this combat task perform exactly the same.

Furthemore, a new atlas file containing configurations for animation of this tower is added via the AnimationRenderComponent(). The Droid Tower 

(TNT Tower)[TNT-Tower]

## Fire Tower
The Fire Tower is named such because of its ability to shoot projectiles that leave a `burn` effect when hit. More about how the projectile side of things work, you can refer to the (mention the fire projectile page). This tower also implements the same component architecture. Differences from other towers include a different configuration file(for health, attack damage and cost of the tower), a separate combat Task for animation triggering and projectile spawning, and a different animationController (FireTowerAnimationController "maybe add the page reference to the controller"). All the different configurations from the config file are loaded using the `CombatStatsComponent` and the `CostComponent`. Similar to other towers, the `AiTaskComponent` loads the `FireTowerCombatTask` and handles switching the state of tower along with animation triggering. The animations triggered by the combat task are listened by the `AnimationRenderComponent` which performs the animations based on the triggers. All the animations, including the death animation, once performed in a sequential order look something like this:

![Fire Tower](https://github.com/UQcsse3200/2023-studio-3/assets/90083703/5f238e77-db92-41fb-b034-9a6e8792d438)

## Stun Tower
As the name suggests, the stun tower shoots a projectile that stuns the enemy when it hits. More about how the stun projectile work can be found at the (refer the page here) page. This tower also implements the same component structure. Different values for health, attack damage and cost are loaded from the config file. The AiTaskComponent for this tower implements the `StunTowerCombatTask`. This task behaves very similar to previously mention `FireTowerCombatTask` and changes the state of the tower using the finite state machine, implemented in the `updateTowerState` method, and triggers the animations for the tower. Identical as before, the `AnimationRenderComponent` listens for the triggered events and performs the required animations. Finally, all the animations performed in a sequential order look as below:

![Stun Tower](https://github.com/UQcsse3200/2023-studio-3/assets/90083703/0041e801-de91-4f66-8070-6d1a3488b590)

