## Base Projectile function `createBaseProjectile()`

The function `createBaseProjectile()` is responsible for assigning the base components for all projectiles within game. The components added for base projectiles are `PhysicsComponent()`, `PhysicsMovementComponent()`, `hitBoxComponent()` and an AI component `TrajectTask()` which focuses on the direction of the projectile.
<img width="408" alt="image" src="https://github.com/UQcsse3200/2023-studio-3/assets/121275444/03ba098a-3a65-49ba-832f-69a2a0249842">

![BaseProjectile UML](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/52498d95-5596-430e-b8a6-aa405837053b)


## Creating a FireBall Projectile `createFireBall()`

This function will build upon the `createBaseProjectile()` and adds more specific components for the fireball. It will add `TouchAttackComponent()` and `CombatStatsComponent()`. Then it will also set the speed depending on the parameter by accessing `PhysicsMovementComponent()` and the `.setSpeed()` function. Within the `TouchAttackComponent()`, there is an optional knockback parameter which accepts a float and determines how far enemies will be knocked back. Another parameter is the disposeOnHit, which accepts a boolean that determines whether the projectile will disappear on contact.
<img width="545" alt="image" src="https://github.com/UQcsse3200/2023-studio-3/assets/121275444/6954f708-b2b4-453e-9aec-ceec99671b00">

## Creating an AOE Projectile `createAOEFireBal()`

This function builds upon `createFireBall()`. It will add only one new component which is the `AoeComponent()` which takes in one parameter and sets the size of the Aoe. The aoe projectile will after colliding with an enemy, explode and deal damage to enemies around it. 
<img width="496" alt="image" src="https://github.com/UQcsse3200/2023-studio-3/assets/121275444/a980e0d5-70fc-4ade-9dbc-045436ca3f71">

The image used for Projectiles within game:
![projectile](https://github.com/UQcsse3200/2023-studio-3/assets/121275444/13e833b0-d7d7-42f1-9ad8-fa372b076b7a)


