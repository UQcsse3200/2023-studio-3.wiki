To test each task of the General Mobs feature, a mix of JUnit tests and other tests during gameplay have been implemented.

# BaseEntityConfig
## BaseEnemyConfig 
As this acts as a container the only JUnit testing written was the initialisation of the class and the `idGeneration`. This was done by ensuring no exceptions were thrown, and the `toString` matches the expected entity created. Tests for this were written under `EnemyTest`.

```java
@Test
void idGeneration() {
   BaseEnemyConfig enemy1 = new BaseEnemyConfig(drops, closeRange, longRange);


   BaseEnemyConfig enemy2 = new BaseEnemyConfig(drops, closeRange, longRange);
   assertNotEquals(enemy1.getId(), enemy2.getId());
   assertEquals(enemy1.getId() + 1, enemy2.getId());
}
```

## Weapon, Melee & PredefinedWeapons
These are base implementations and do not have functionality, and therefore only initialisations is required to test for. This was done by hand by implementing `Melee` and `Weapon` in `PredefinedWeapons`. Predefined weapons are used on the Xeno enemy and were tested at runtime by adding some of the attributes to close and long-range abilities of the enemies. For further development, tests for these should be implemented.

## CombatStatsComponent
There were two JUnit tests made to test that the random function worked, ensuring that random long range and close range were selected if more than one was viable. 

```java
@Test
void shouldBeRandom() {
 CombatStatsComponent combat = new CombatStatsComponent(100, 20);
 ArrayList<Integer> possible = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));
 ArrayList<Integer> dropped = new ArrayList<>();
 for (int i = 0; i < 20; i++) {
     dropped.add(combat.pickRandom(possible));
 }
 assertFalse(Arrays.stream(dropped.toArray()).allMatch(t -> t == dropped.get(0)));
}
```
The other test implemented was to check that the state correctly changes based on the current health of the entity. Other testing for the weapon selection was done during runtime. This was conducted in hand with `TouchAttackComponent` that would correctly select a long range if there were no close range, and that objects were randomly selected. Writing the tests for these is possible however, complex and was avoided and tested by hand.

## TouchAttackComponent
To check the implementation of the selection of weapons and applying the correct damage, the change in health before and after attack was measured. All ghosts were initialised with abilities and the player would move to the target while the game is running, and the printed stats were checked.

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

Again, since the spawning of mobs was implemented within a private method, testing the spawning locations using JUnit testing did not seem to be plausible. Consequently, the functionality of randomly selecting a world tile to spawn in was verified by a simple print statement to standard output. There was an associated print statement for each mob which showed its spawning coordinates. When this print statement was executed, it could be confirmed that the Xeno mob was successfully spawning on the map.
