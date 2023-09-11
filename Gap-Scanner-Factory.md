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

![EngineerFactoryGapScannerFactorySequenceDiagram](https://github.com/UQcsse3200/2023-studio-3/assets/111224176/81123130-c028-4240-bcbe-0a17300374b2)

## UML Diagram

The class structure of the GapScanner Factory and ScannerTask is shown in the following UML diagram

![GapScannerFactory UML](https://github.com/UQcsse3200/2023-studio-3/assets/111224176/f0b75a8f-2d78-4a10-87a4-7d613f84a6bf)
