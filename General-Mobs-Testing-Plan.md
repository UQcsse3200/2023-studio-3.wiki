To test each task of the General Mobs feature, a mix of JUnit tests and other tests during gameplay have been implemented.

# Mob Base Entity Class
TEXT HERE

# Xeno Grunt Designs and Animations
TEXT HERE

# Mob Interactions with Towers/Projectiles
As the projectile shooting has not yet been incorporated with the mob entities, a print statement has been included which occurs whenever the `ShootTask` is initiated. This task prints to the terminal and is initiated in the `start()` function of the class. 
```java
  @Override
  public void start() {
    super.start();
    System.out.println(this.message);
  }
```

During gameplay, if the window is minimised and not on full-screen mode, these print statements can be seen whenever the player moves within range of the Xeno Mob Entity. In future work, the projectiles will be implemented with this class so that the mob shoots projectiles at a specified target. The expected print message is given below, where `target` is the Entity moving within range of the mob (in this case, the player).
```java
this.message = "Shoot Task Activated " + target;
```

# Mob Movement & Spawning
When attempting to test the movement, since the `getDirection()` function was a private helper function, it was unable to be called and tested within a JUnit test. Consequently, the functionality of mob movement was verified visually.

<img width="900" alt="Screenshot 2023-08-29 134638" src="https://github.com/UQcsse3200/2023-studio-3/assets/128758122/07c56ce1-b66e-4ed4-a583-2e8c356022a0">

As seen, the mobs move in a straight line toward the left side of the map. This matches the expected functionality of the `WanderTask`, where the target position is set by the `getDirection()` helper function. 

Again, since the spawning of mobs was implemented within a private method, testing the spawning locations using JUnit testing did not seem to be plausible. Consequently, the functionality of randomly selecting a world tile to spawn in was verified by a simple print statement to standard output. There was an associated print statement for each mob which showed its spawning coordinates. When this print statement was executed, it could be confirmed that the Xeno mod was successfully spawning on the map.
