## Base Projectile function `createBaseProjectile()`

The function `createBaseProjectile()` is responsible for assigning the base components for all projectiles within game. The components added for base projectiles are `PhysicsComponent()`, `PhysicsMovementComponent()`, `hitBoxComponent()` and an AI component `TrajectTask()` which focuses on the direction of the projectile.
<img width="408" alt="image" src="https://github.com/UQcsse3200/2023-studio-3/assets/121275444/03ba098a-3a65-49ba-832f-69a2a0249842">

![BaseProjectile UML](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/52498d95-5596-430e-b8a6-aa405837053b)

![ProjectileAnimationController](https://github.com/UQcsse3200/2023-studio-3/assets/140469892/941bb858-8ebd-4284-839a-6df4d13edf99)


## Creating a Fireball Projectile `createFireBall()`

This function will build upon the `createBaseProjectile()` and adds more specific components for the fireball. It will add `TouchAttackComponent()` and `CombatStatsComponent()`. Then it will also set the speed depending on the parameter by accessing `PhysicsMovementComponent()` and the `.setSpeed()` function. Within the `TouchAttackComponent()`, there is an optional knockback parameter which accepts a float and determines how far enemies will be knocked back. Another parameter is the disposeOnHit, which accepts a boolean that determines whether the projectile will disappear on contact.
<img width="545" alt="image" src="https://github.com/UQcsse3200/2023-studio-3/assets/121275444/6954f708-b2b4-453e-9aec-ceec99671b00">

## Creating an Effect Projectile `createEffectProjectile()`

This function builds upon `createBaseProjectile()` and creates a projectile that applies an effect from the [Effects Component](Effects-Component) class to the target entity and creates animations for the projectile.

<img width="450" alt="image" src="https://github.com/UQcsse3200/2023-studio-3/assets/88090962/35f2fc77-cc21-446f-ad86-2b212755c15e">

## Creating a Mob Ball Projectile `createMobBall()`

This function builds upon `createBaseProjectile()` and creates a projectile with a green design and rolling animation.

```Java
public static Entity createMobBall(short targetLayer, Vector2 destination, Vector2 speed) {
    Entity projectile = createBaseProjectile(targetLayer, destination, speed);

    AnimationRenderComponent animator = 
      new AnimationRenderComponent(
        ServiceLocator.getResourceService()
          .getAsset("images/projectiles/mobProjectile.atlas", TextureAtlas.class));

      animator.addAnimation("rotate", 0.15f, Animation.PlayMode.LOOP);

    projectile
        .addComponent(animator)
        .addComponent(new MobProjectileAnimationController());

    projectile
        .getComponent(AnimationRenderComponent.class).scaleEntity();

    return projectile;
  }
```
Image used within game ![enimiesBall2](https://github.com/UQcsse3200/2023-studio-3/assets/108577988/c963c142-1661-4325-8c3b-48e0adc91b67)

## Creating a Pierce Fireball Projectile `createPierceFireBall()`

Pierce fireball builds upon `createBaseProjectile()` and creates a fireball that does damage to its target but won't self destruct on impact.
```Java
public static Entity createPierceFireBall(short targetLayer, Vector2 destination, Vector2 speed) {
    Entity fireBall = createPierceBallAnim(targetLayer, destination, speed);
    fireBall.getComponent(TouchAttackComponent.class).setDisposeOnHit(false);
    fireBall.getComponent(TouchAttackComponent.class).setKnockBack(0f);

    return fireBall;
}

public static Entity createPierceBallAnim(short targetLayer, Vector2 destination, Vector2 speed) {
    Entity projectile = createBaseProjectile(targetLayer, destination, speed);

    AnimationRenderComponent animator = new AnimationRenderComponent(ServiceLocator.getResourceService()
                                        .getAsset("images/projectiles/pierce_anim.atlas", TextureAtlas.class));
    animator.addAnimation(START_ANIM, 0.05f, Animation.PlayMode.LOOP);
    projectile
            .addComponent(animator)
            .addComponent(new PierceProjectileAnimationController());

    return projectile;
}
```

