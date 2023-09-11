# Introduction

The Gap scanner factory class creates scanner entities that detect the absence of towers and engineers, and the presence of mobs within approximately half the length of the lane. This triggers spawning of engineers by the attached [ScannerTask](Scanner-Task).

## Scanner Entities

Scanner entities have no visual, collider, or hitbox components. They have a PhysicsComponent which allows them to use raycasts for scanning, and an AITaskComponent which allows them to run the ScannerTask.
A Single scanner entity is spawned at the far left end of each lane, and remains there for the duration of the game.

## Usage

Scanner entities can be instantiated and spawned by

```
Entity scanner = GapScannerFactory.createScanner();
spawnEntityAt(scanner, <position>, true, true);
```

## Sequence Diagram

The logical flow of GapScanner and ScannerTask are illustrated in the following sequence diagram

![](https://github.com/UQcsse3200/2023-studio-3/blob/main/source/wiki/team-2/EngineerFactory%20and%20GapScannerFactory%20Sequence%20Diagram.png)

## UML Diagram

The c

lass structure of the GapScanner Factory and ScannerTask is shown in the following UML diagram

![GapScannerFactory UML](https://github.com/UQcsse3200/2023-studio-3/assets/111224176/0d8f1853-b74d-4ca8-ac10-3def5842128c)