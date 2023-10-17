Projectile effects in this game will include a variety of visual, aural, and practical components that enhance the entire gaming experience. These effects seek to replicate the chaos and ferocity of combat while giving players constructive criticism and boosting immersion in the game.
 Projectiles in the game are intended for both the Engineers and the mobs in the game area each defined with respective target layers.

# The base Projectile

* The `createBaseProjectile` method in the 'ProjectileFactory' class is responsible for creating a basic projectile entity that serves as a template for other projectile types in the game. It's a generic method for creating projectiles with common characteristics.

![Screenshot (312)](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/9afcf9c1-bbc3-4025-9d14-57e2bae3d941)

***

*  UML depicting the Relation/Hierarchy of the Components

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/fc6750af-bf2d-4d49-a60e-d36cf2a7139b)


# Creating projectiles

1. The method `spawnProjectile` in 'ForestGameArea' class can be used to spawn projectiles that will be directed towards the specified target layer 

Position - Position of the attacking Entity                                                                                                                                                                     
Target layer - The enemy layer of the attacking entity                                                                                                                 
Direction - Of which the projectile should be animated (Towards Mob or Towards Engineers)                                                                                         
Speed - Respective speed of the projectile 

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/2c6505da-9df7-441b-97e0-eda103883856)

2. The method `spawnMultiProjectile` in 'ForestGameArea' class can be used create several projectiles having similar properties but different destinations.

Position  -  The position of the Entity that's shooting the projectile.
Target Layer  - The enemy layer of the "shooter".
Direction   -  The direction the projectile should head towards.
Space  -  The space between the projectiles' destination.
Speed  -  The speed of the projectiles.
Quantity  -  The amount of projectiles to spawn.

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/48057a4a-0bce-4712-ac64-18eea656a63c)

3. The method `spawnEffectProjectile` in "ForestGameArea' returns the type of projectile which has AOE damage.

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/422b3b48-9ec7-4161-ac07-541f4dc29498)

# Interaction between classes when creating a projectile and animating it

Instance taken for depicting the fireball projectile interaction
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/4ed37dad-e853-456a-9427-86ec33920e9e)

# Projectiles Used for attack elements in the game

Fireball : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/1e45310f-78b1-4d25-ad1b-deba040deb81)                                     
Stun Effect : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/7efe788f-f4a9-4bc7-afc2-b04916e4fa63)                                        
Snow ball Effect : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/3bed055b-c257-42e1-8f75-e453dda27ac4)                                
Mob Xeno attack : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/a1272aee-1667-4739-b1f0-2aa2244bb3be)                                  
Mob King attack : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/60c38342-95de-4224-a2ec-727ce3c1c59b)                                   
Pierce : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/9468a8e4-1e37-4f94-88af-11428942c902)                                    
Ricochet : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/d1f9d539-862c-4531-81e6-7b8323f14495)                                            
Fireworks : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/6a77587b-df12-4aa8-91de-c13eaa5cea2a)                                         
Archer : ![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/8b71817e-468f-4f86-968c-93cc82b064cd)










