# Introduction
The [Xeno Grunt](https://pixramen.itch.io/2d-action-platformer-sci-fi-enemy-xeno-grunt) is a basic enemy mobs which spawns in high volume down each lane, capable of shooting at the tower directly in front, or swinging at it once close enough.

This is the first basic mob to be implemented, and as such has a basic but diverse ability set, which serves as the basis for future general mob implementations.

## Run Animations
The Xeno Grunt run animations are simple 8 frame loops, read from the xeno-grunt-run.png and xeno-grunt-run-damaged.png by xenoGruntRunning.atlas and xenoGruntRunningDamaged.atlas respectively.
![xeno-grunt-run](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/cd1e8d97-03e5-451f-b45c-66d60e41ac29)
![xeno-grunt-run-damaged](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/99b2ba26-6547-4b5d-83b6-f655b80cefde)

## Attack Animations
Attack animations are read from the xeno-grunt-melee-attack.png and xeno-grunt-range-attack.png by xenoGruntRangedAttack.atlas and xenoGruntMeleeAttack.atlas respectively. These animations operate on different loop lengths, with the first melee attack having a 9 frame loop, the second melee attack having a 6 frame loop, and the ranged attack having a 5 frame loop.
![xeno-grunt-melee-attack](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/742f7260-b37d-42f4-83b5-8b4496dae6ec)
![xeno-grunt-range-attack](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/243f2f00-2319-464c-b5fc-a19cfaf1d5a1)

## Death Animations
The death animation is read from xeno-grunt-death.png by xenoGruntDeath.atlas, and has a 5 frame loop. This sprite sheet has been made up from the separate PNGs xeno-grunt-death-falling.png and xeno-grunt-death-grounded.png.
![xeno-grunt-death](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/ec3bb3d3-8797-4741-b67f-1ae937919b81)

## XenoAnimationController Class
The `XenoAnimationController` class listens for the events relating to the Xeno Grunts ability set, and has been set up to play the relevant animation once detected.

## Testing