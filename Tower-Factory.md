# Introduction
Everything that exists in the game is an Entity. Entities on their own cannot do anything as much but act as containers in which components can be added which inevitably gives them their functionality and character.
One of the main entities to be created in the game are Towers. In order to create tower entities and provide them with relevant components, a TowerFactory class has been implemented. The following part of this page explains how everything works in the TowerFactory class.

## Base Tower function: `createBaseTower()`
The function createBaseTower is in charge of assigning fundamental functional components such as the collider component, hitbox component, and Physics components that are identical for all entities. This function creates a base entity that can be further given special components. All the required components can be added simply by `.addComponent()` method.

An example of adding a `ColliderComponent()` to the `tower` entity.
```java 
Entity tower = new Entity()
    .addComponent(new ColliderComponent())
```

## Creating a WeaponTower using `createWeaponTower()`.
This function uses the base entity created by `createBaseTower` function mentioned above and adds the (here add the link to added tasks)`AITaskComponent`, `AnimationRenderComponent` and all other components required by the weaponTower entity.

The `createWeaponTower()` function adds all different components required by the Tower entity. The `configs.weapon` file loads necessary attributes which serve as variable values for other components.

The AITaskComponent assigns a list of tasks with their priority to the weapon tower. The animationRenderComponent is responsible for the idle, stowing, firing and deploying animations. Further down, other required components are added to the base entity created before. More information about how components work can be found at [Components](Components) page.

The **Wall** tower is initialized using `createWallTower` function in a similar manner to `createWeaponTower`. Since wall towers are just obstruction in mobs path, only `CombatStats` and `CostComponent` are added.