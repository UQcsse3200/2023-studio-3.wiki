Projectile effects in this game will include a variety of visual, aural, and practical components that enhance the entire gaming experience. These effects seek to replicate the chaos and ferocity of combat while giving players constructive criticism and boosting immersion in the game.
 Projectiles in the game are intended for both the Engineers and the mobs in the game area each defined with respective target layers.

# The base Projectile

* The `createBaseProjectile` method in the 'ProjectileFactory' class is responsible for creating a basic projectile entity that serves as a template for other projectile types in the game. It's a generic method for creating projectiles with common characteristics.

![Screenshot (312)](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/9afcf9c1-bbc3-4025-9d14-57e2bae3d941)

***

*  UML depicting the Relation/Hierarchy of the Components

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/fc6750af-bf2d-4d49-a60e-d36cf2a7139b)


# Creating projectiles

1. The method `spawnProjectile` is created to spawn projectiles that will be directed towards the specified target layer 

Position - Position of the attacking Entity                                                                                                                                                                     
Target layer - The enemy layer of the attacking entity                                                                                                                 
Direction - Of which the projectile should be animated (Towards Mob or Towards Engineers)                                                                                         
Speed - Respective speed of the projectile 

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/2c6505da-9df7-441b-97e0-eda103883856)

2.