# Introduction
The `MobAttackTask` is used to allow the NPC general mobs to interact with the towers and engineers, by either shooting projectiles or performing a melee attack. The method determines how far it is from a tower/engineer in its lane and based on this, performs an attack action. If it has not yet reached the tower, it will stop and shoot a projectile, before continuing to move forward. If it has reached its target, it will stop shooting projectiles and instead perform a melee (close-ranged) attack.

## Usage
The 'MobAttackTask' is added to all NPC entities, in the 'NPCFactory'. It requires two arguments; `int priority`, which denotes the task priority when targets are detected (handled by the `PriorityTask` class) and; `float maxRange`, which denotes the maximum effective range of the weapon mob and determines the detection distance of targets. All general mobs are created in the `NPCFactory` using the `createBaseNPC`, and after adding the `AIComponent` the `MobAttackTask` can be added. An example is shown below for create a Xeno Grunt entity and adding the task.

```java
Entity xenoGrunt = createBaseNPC(target);
AITaskComponent ai= new AITaskComponent();
xenoGrunt.addComponent(ai);
xenoGrunt.getComponent(AITaskComponent.class).addTask(new MobAttackTask(priority, maxRange));
```

## Methods
Below explains the key methods found in this task that implement the functionality of detecting targets and performing the attack action.

### updateMobState()
`updateMobState()` is a state machine that tracks the current state of the mob. These states are either IDLE, FIRING, DEPLOY or STOW. Depending on which state the mob is in, it detects if there is a target in sight for it to attack, using the `isTargetVisible` method (explained below), and then changes states based on the result. If a target is detected and the mob is in the FIRING or DEPLOY state, the entity will begin attacking. If they have not yet reached the target, this is in the form of a projectile, which are created at regular time intervals. If the mob has reached the target, they will instead begin a melee attack with a weapon.

### isTargetVisible()
The 'isTargetVisible' method returns a Boolean value depending on whether the mob can see a tower or engineer entity in its path. This is done using the `PhysicsEngine` class and `Raycast`.

### meleeOrProjectile()
The `meleeOrProjectile` method uses a custom raycast method to find the closest target to the mob. Based on the distance to the target, the mob will choose a weapon to attack with. If the object does not have a `CombatStatsComponent`, then the function will return null. If it returns null when the mob is in state FIRING or DEPLOY, it will not fire and instead will STOW. If a suitable target is detected (tower or engineer), then the method will return a weapon (melee or projectile) the mob will use to attack the target.

## Sequence and UML Diagram
Insert diagrams here!