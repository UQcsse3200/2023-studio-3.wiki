## TNTDamageComponent Documentation

### Overview

The `TNTDamageComponent` is a specialized game component designed to facilitate damage application and knock-back effects within a particular radius of an entity in a game world. It operates within the LibGDX framework and is specifically geared for games that require area-of-effect damage, often referred to as "splash" damage. This component uses underlying components such as `CombatStatsComponent` and `HitboxComponent` to execute its functionalities.

### How To Use It

To use the `TNTDamageComponent`, you must first add the component to a game entity. Here's a simple example of how to attach it:

```java
TNTDamageComponent tntDamage = new TNTDamageComponent(targetLayer, knockbackForce, radius);
entity.addComponent(tntDamage);
```

### Required Components

Entities that wish to use `TNTDamageComponent` must also have a `CombatStatsComponent` to draw the base damage from. This is critical for ensuring that the damage dealt to target entities is consistent and can be easily managed.

```java
CombatStatsComponent combatStats = new CombatStatsComponent(health, baseAttack);
entity.addComponent(combatStats);
```

### Typical Use-Cases

#### Projectiles

One primary application is for projectile entities. For instance, in a game where a tower throws an area-effect bomb, the bomb projectile would carry a `TNTDamageComponent`. When the projectile reaches its target location, it triggers, applying damage and possibly knock-back to all entities within a certain radius.

#### TNT Tower

Another entity that might use this is the specialized "TNT Tower" in a tower defense game. Unlike a standard defense tower that shoots projectiles, a TNT Tower could use this component to apply area-of-effect damage when it detects an enemy in its range.

### Target Requirements

The target entities must also have a `HitboxComponent` for the damage and knock-back effects to apply, as the `TNTDamageComponent` uses collision detection to identify which entities are within its effect radius. Without a `HitboxComponent`, the target entity won't be considered in the collision event, and thus no damage or effects will be applied to it.
```java
HitbocComponent hitbox = new HitboxComponent();
target.addComponent(hitbox);
```

### Customization

The component offers a high degree of customization:

- `targetLayer`: Specify which layer of entities are valid targets (e.g. PhysicsLayer.NPC).
- `knockbackForce`: Set the magnitude of the knock-back effect.
- `radius`: Define the radius within which the damage and knock-back effect will apply.



### Best Practices

- Ensure that all entities that are supposed to interact with `TNTDamageComponent` have a `HitboxComponent`.
- While attaching this component to an entity, make sure to also attach a `CombatStatsComponent` to the same entity.
- Clearly define the `targetLayer` to ensure that the component interacts only with the intended set of entities.

### Test Plan 

TNTDamageComponent had been tested according to the [TNTDamageComponent Test Plan](TNTDamageComponent-Test-Plan)
### Summary

In summary, the `TNTDamageComponent` provides a robust and flexible way to manage splash damage and knock-back effects in a game. It is particularly well-suited for projectile and specialized towers. With careful configuration and the right complementary components, `TNTDamageComponent` can add a significant layer of complexity and engagement to a game.