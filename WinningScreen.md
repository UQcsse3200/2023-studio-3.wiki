# WinningScreen Class

The `WinningScreen` class is responsible for displaying the winning screen in a LibGDX-based game. When a player successfully completes a level, this screen appears, offering options to exit the game or return to the main menu. It includes background visuals, UI elements, and sound effects to enhance the player's experience.

## Class Overview

The `WinningScreen` class plays a vital role in providing a positive and rewarding experience for the player. It incorporates the following key features:

- Display of a background image that sets the visual theme for the winning screen.
- UI elements, including buttons for exiting the game and returning to the main menu.
- Management of player preferences to track the highest level reached.
- Resource loading and management, including fonts and sounds.

## Class Structure

The class structure is as follows:

### Fields

- `game`: A reference to the main game object for interaction with other game components and screens.
- `batch`: A `SpriteBatch` for rendering the screen.
- `backgroundTexture`: A `Texture` representing the background image.
- `backgroundSprite`: A `Sprite` used for rendering the background image.
- `preferences`: A `Preferences` object for storing and retrieving player preferences.
- `font`: A `BitmapFont` for customizing text appearance.
- `stage`: A LibGDX `Stage` for managing UI elements and input processing.
- `resourceService`: A `ResourceService` for loading and managing game resources.

### Constructors

The class has a single constructor for initializing the screen with assets and buttons. It accepts a reference to the game instance.

```java
public WinningScreen(GdxGame game)
```

### Methods

- `show()`: Called when the screen becomes active, it sets up UI elements, resources, and buttons for user interaction.
- `render(float delta)`: Renders the screen visuals, including the background image and UI elements.
- `dispose()`: Disposes of all resources and assets when they are no longer needed.

## Usage

To use the `WinningScreen` class, create an instance and pass a reference to the main game object. The screen will be displayed when a player successfully completes a level.

```java
WinningScreen winningScreen = new WinningScreen(game);
```

## Features

- **Background Image**: The screen displays a background image that reinforces the winning theme, contributing to the player's sense of accomplishment.

- **UI Elements**: The screen includes buttons for:
  - Exiting the game.
  - Returning to the main menu.

- **Player Progress**: The screen tracks the player's progress and updates the highest level reached in player preferences.

- **Resource Management**: The class effectively manages resources, including fonts and potential sound effects (which can be enabled by uncommenting relevant lines).

## Example Usage

```java
WinningScreen winningScreen = new WinningScreen(game);
```

The `WinningScreen` class offers a pivotal part of the game experience, ensuring that players are rewarded and can seamlessly transition between game levels and the main menu. It enhances the overall gameplay in LibGDX-based games.


## Image Source

The background image used in the `WinningScreen` class is produced by [Ideogram AI](https://ideogram.ai/). This image is designed to enhance the visual aesthetics of the winning screen and contribute to a positive player experience. Proper attribution and licensing should be ensured when using images from external sources in a game project.

