Certainly, here's a combined version of the provided code for the "New Levels Task" wiki page:

# New Levels Task

## Introduction

The "New Levels Task" involves the creation of game screens for different environments or levels in the game. This task focuses on the implementation of three distinct game screens: Desert, Ice, and Lava. Each screen represents a unique game environment, complete with its assets, rendering, physics, and user interface components.

## DesertGameScreen

### Overview

The `DesertGameScreen` class represents the game screen for the desert environment. It provides the following functionalities:

- Initialization of game services and resources.
- Setting up the game camera and rendering.
- Handling input and user interface elements.
- Managing the game's physics engine.
- Loading and unloading game assets.

### Features

- Orthographic camera setup.
- Integration with physics and rendering services.
- Asset loading and management.
- User interface creation.
- Game screen lifecycle management.



## IceGameScreen

### Overview

The `IceGameScreen` class serves as the game screen for the icy environment. It shares several features and functionalities with the `DesertGameScreen`. However, it is customized to match the icy theme of the game level.

### Features

- Orthographic camera setup.
- Integration with physics and rendering services.
- Asset loading and management.
- User interface creation.
- Game screen lifecycle management.


## LavaGameScreen

### Overview

The `LavaGameScreen` class is designed for the lava-themed game environment. Like the previous screens, it provides essential game functionalities, including physics simulation, rendering, and input handling.

### Features

- Orthographic camera setup.
- Integration with physics and rendering services.
- Asset loading and management.
- User interface creation.
- Game screen lifecycle management./


## GameLevelData

### Overview

The `GameLevelData` class is responsible for managing the selected game level. It stores the selected level's identifier and provides methods to access and modify this data.

### Features

- Storage of the selected game level.
- Getter and setter methods for the selected level.

```java
package com.csse3200.game.screens;

public class GameLevelData {
    private static int selectedLevel = -1;

    public static int getSelectedLevel() {
        return selectedLevel;
    }

    public static void setSelectedLevel(int level) {
        selectedLevel = level;
    }
}