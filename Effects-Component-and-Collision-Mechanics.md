## Overview

Component class in charge of the projectile effects for both single target projectiles and AOEs. The effects can be used in conjunction with different collision mechanics

### Effects implemented in this class:
* Fire ball: Deals damage to target based on hosts' CombatStatsComponent.
* Burn: applies 5 ticks of damage from hosts' CombatStatsComponent over 5 seconds.
* Slow: applies slow effect to targetEntity. If entity is a mob, speed and firing rate will be slowed. If entity is a tower, firing rate will be slowed.
* Stun: applies stun effect to a target entity for 5 seconds.

Refer to [Projectile Factory](Projectile-Factory) on how to use functionality from this class.