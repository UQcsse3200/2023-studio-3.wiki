# HelpScreen

The Help Button on the Main Menu screen aims to introduce the user to the game through descriptions of mobs, boss mobs, towers, game description and how to play along with a basic tutorial for the game.
***
![UML](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/6a0522ad-cafa-49f8-b85d-5b0d7fb258d9)

UML of various classes in the Help Screen
***
![Sequence_Diagram](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/1d6dc90e-0494-4f2c-b262-aa5bd11d470b) 

Sequence Diagram of various classes in Help Screen
***
## Table of Contents
1. [GdxGame](#GdxGame)
2. [TutorialScreen](#TutorialScreen)
3. [TowerSelectionInstruct](#TowerSelectionInstruct)
4. [TutorialOkButton](#TutorialOkButton)
5. [TutorialForestGameArea](#TutorialForestGameArea)
6. [TerrainComponent](#TerrainComponent)
7. [ProjectileEffects](#ProjectileEffects)
8. [PauseMenuFactory](#PauseMenuFactory)
9. [PauseMenuDisplay](#PauseMenuDisplay)
10. [PauseMenuButtons](#PauseMenuButtons)
11. [Entity](#Entity)
12. [AssetLoader](#AssetLoader)
13. [PauseCompTutorial](#PauseCompTutorial)
14. [ServiceLocator](#ServiceLocator)
15. [ResourceService](#ResourceService)

### GdxGame
- **Description:** The `GdxGame` class serves as the main entry point for the game. It manages the game's various screens, such as the tutorial screen and the main game screen.
- **Key Functions:**
  - `create()`: Initializes the game.
  - `setScreen()`: Switches between different game screens.
  - `dispose()`: Disposes of resources when the game exits.
- **Connected Classes:** TutorialScreen, TutorialForestGameArea, ServiceLocator.

### TutorialScreen
- **Description:** The `TutorialScreen` class is a screen in the game that presents the tutorial to the player. It guides players through the game's mechanics and objectives.
- **Key Functions:**
  - `create()`: Sets up the tutorial screen.
  - `show()`: Shows the screen.
  - `render()`: Renders the screen.
- **Connected Classes:** TowerSelectionInstruct, TutorialOkButton, TutorialForestGameArea, GdxGame.

### TowerSelectionInstruct
- **Description:** The `TowerSelectionInstruct` class is a UI component that displays instructions for tower selection in the game.
- **Key Functions:**
  - `create()`: Initializes the UI component.
  - `addActors()`: Adds actors (UI elements) to the screen.
  - `dispose()`: Disposes of resources.

### TutorialOkButton
- **Description:** The `TutorialOkButton` class represents a UI component that displays an "OK" button for a tutorial screen.
- **Key Functions:**
  - `create()`: Initializes the UI component.
  - `addActors()`: Adds actors (UI elements) to the screen.
  - `dispose()`: Disposes of resources.

### TutorialForestGameArea
- **Description:** The `TutorialForestGameArea` class represents the forest area of the game. It includes terrain and dynamic entities.
- **Key Functions:**
  - `create()`: Sets up the game area, including terrain and entities.
  - `spawnMob()`: Spawns enemies on the map.
  - `dispose()`: Disposes of resources.
- **Connected Classes:** TerrainComponent, ProjectileEffects, Entity, AssetLoader.

### TerrainComponent
- **Description:** The `TerrainComponent` class represents the terrain of the game, including the map and obstacles.
- **Key Functions:**
  - `createTerrain()`: Creates the terrain of the game.
  - `getTileSize()`: Returns the size of a map tile.
- **Connected Classes:** TutorialForestGameArea, Entity.

### ProjectileEffects
- **Description:** The `ProjectileEffects` class manages the effects related to projectiles in the game, such as explosions.
- **Key Functions:**
  - `createProjectileEffects()`: Initializes projectile effects.
  - `spawnExplosion()`: Spawns an explosion effect.
- **Connected Classes:** TutorialForestGameArea, Entity.

### PauseMenuFactory
- **Description:** The `PauseMenuFactory` class is responsible for creating the pause menu in the game.
- **Key Functions:**
  - `createPauseMenu()`: Creates the pause menu.
  - `createResumeButton()`: Creates a "Resume" button.
- **Connected Classes:** PauseCompTutorial, PauseMenuDisplay.

### PauseMenuDisplay
- **Description:** The `PauseMenuDisplay` class handles the display of the pause menu in the game.
- **Key Functions:**
  - `initializePauseMenu()`: Initializes the pause menu.
  - `showPauseMenu()`: Displays the pause menu.
- **Connected Classes:** PauseMenuFactory, Entity.

### PauseMenuButtons
- **Description:** The `PauseMenuButtons` class is responsible for creating various buttons in the pause menu.
- **Key Functions:**
  - `createMainButton()`: Creates a "Main Menu" button.
  - `createQuitButton()`: Creates a "Quit" button.
- **Connected Classes:** PauseMenuFactory
***
In the testing phase, we initially attempted to simulate various scenarios through general mocking by creating a test file. However, it became evident that this approach was not feasible. Consequently, we shifted to a more visual approach. This testing method involved a series of actions, such as adjusting the screen resolution from the settings menu, and repeatedly minimizing and maximizing the screen. The primary goal was to verify the consistency of the sprites with both the background image and the background image in relation to changes in screen size.



