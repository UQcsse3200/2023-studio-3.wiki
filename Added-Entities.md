**New Tower entities are initialized under the TowerFactory class.**

The function createBaseTower is in charge of assigning fundamental functional components such as the collider component, hitbox component, and Physics components that are identical for all entities.

The `createWeaponTower()` function adds all different components required by the Tower entity. The `configs.weapon` file loads necessary attributes which serve as variable values for other components.

The AITaskComponent assigns a list of tasks with their priority to the weapon tower. The animationRenderComponent is responsible for the idle, stowing, firing and deploying animations. Further down, other required components are added to the base entity created before. More information about how components work can be found at [Components](Components) page.

The **Wall** tower is initialized using `createWallTower` function in a similar manner to `createWeaponTower`. Since wall towers are just obstruction in mobs path, only `CombatStats` and `CostComponent` are added.