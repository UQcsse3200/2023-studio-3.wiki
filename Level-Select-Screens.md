# Introduction
The Level-Select-Screen provides a way for the planet to choose different levels, this is done by clicking on a planet.
<div>
<img src='https://github.com/UQcsse3200/2023-studio-3/assets/89724672/f355f8d3-0ecc-40f7-b762-e7308ab7eaf9' width='1000' >
</div>
After clicking one of the planet events above you will load into a turret select screen, eventually taking you to the main game. 

# Development
The animation is based on how many render calls have occurred through the process, with this you can control how fast the planets spin. Below is the `spawnPlanets()` method:
```java
private void spawnPlanets() {
    // Spawn desert planet
    spawnPlanet(150, 150, Planets.DESERT[0], Planets.DESERT[1], "Desert", 1, (int) (timeCounter * 60) % 60 + 1);
    // Spawn ice planet
    spawnPlanet(150, 150, Planets.ICE[0], Planets.ICE[1],"Barren_or_Moon", 2, (int) (timeCounter * 60) % 60 + 1);
    // Spawn lava planet
    spawnPlanet(200, 200, Planets.LAVA[0], Planets.LAVA[1],"Lava", 1, (int) (timeCounter * 60) % 60 + 1);

    spawnPlanetBorders();
}
```
where the $7^{\text{th}}$ parameter controls the which frame to spawn. Here `timeCounter` is the amount of time that the user has been on the screen.

# Changing level
The level is changed [here](https://github.com/UQcsse3200/2023-studio-3/blob/456a6d730a8472af1312954d6eafe8b07ad1bc2e/source/core/src/main/com/csse3200/game/screens/LevelSelectScreen.java#L102C62-L102C62). Each specific planet has an attached `id` to it, which can be used to set the screen to a certain level.

## Test Plan
Due to the state of UI, it cannot be directly JUNIT/mockito tested. Here is a test plan for the screen.
- [x] Background appears
- [x] Display text correctly displays and animates
- [x] Planets appear in the correct position 
- [x] Planets spin at the correct speed
- [x] When hovering a planet, the planet is highlighted with a blue indicator
- [x] When clicking a planet, screen correctly changes to the turret selection screen.

3 manual tests were conducted and a crash bug was found when clicking a planet, this is due to a resolution issue. See (Issue #149)