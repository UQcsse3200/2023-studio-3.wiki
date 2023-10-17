#Animation Render Component UML 

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/9d93bbe2-f50a-47bd-a274-92aaedc95d2d)

# Adding the Animations

* Animation when stun effect is the attacking source 

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/3bb08373-6d7c-49f0-ad47-6e85462f52d1)

the code can be used to define various actions for a projectile. First, it attaches an EffectsComponent to the projectile, which is responsible for applying specific effects, in this case, a "stun" effect, to the projectile. Next, it sets up an AnimationRenderComponent called "animator" to handle the rendering of animations associated with the projectile. Two animations, "START_ANIM" and "stun," are added to this component. Finally, the code attaches the "animator" component and a "StunEffectProjectileAnimationController" component to the projectile.
The in game animation looks like below:
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/b2f23c3c-a7d8-498c-be09-e51750d751f1)


* Animation when slow effect is the attacking source

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/2f132949-eae1-46b6-94fd-764d9016c430)
Same as the above case this code can be used in the animation rendering, the only difference being the effect slow in this case rather than stun.
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/de901b6b-5956-4d59-821d-f6df7d7cf191)


The same code method is used with different animations in the code for effectProjectiles and For them to have a start operation , the `TouchAttackComponent `class is used.

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/5cdf511d-3dd7-4f90-b47a-8b6762dbb24d)



