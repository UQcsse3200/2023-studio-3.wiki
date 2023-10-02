
### Function: getBackgroundTexture() in MainGameScreen 

**Purpose**: The `getBackgroundTexture()` function is used to retrieve the appropriate background texture based on the selected game level.

**Implementation**:

1. **Initialization**: A texture variable named `background` is initialized.
    ```java
    Texture background;
    ```

2. **Determine Texture Based on Selected Level**: The function uses a switch statement to determine which texture to load based on the `selectedLevel`:
    - **Ice (Level 1)**:
        ```java
        case 1:
            background = ServiceLocator.getResourceService().getAsset("images/ice_bg.png", Texture.class);
        ```

      ![image](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/d82bb410-259b-4594-9611-279a5e547ccd)


    - **Lava (Level 2)**:
        ```java
        case 2:
            background = ServiceLocator.getResourceService().getAsset("images/lava_bg.png", Texture.class);
        ```
      
      ![image](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/7ef02561-f1d9-41d9-b327-54a8643ae522)

    - **Default (Other Levels)**:
        ```java
        default:
            background = ServiceLocator.getResourceService().getAsset("images/desert_bg.png", Texture.class);
        ```

      ![image](https://github.com/UQcsse3200/2023-studio-3/assets/114811082/a3e28546-a012-4987-b8ed-f3d78f504384)


3. **Return Background Texture**:
    ```java
    return background;
    ```

The background texture is determined by the selected game level, which is fetched using:
```java
int selectedLevel = GameLevelData.getSelectedLevel();
```
Read Also [Game Level Data](GameLevelData)

This texture is then loaded during the `loadAsset()` function and used for rendering as:
```java
backgroundTexture = getBackgroundTexture();
```

### Rendering Background Texture

Within the `render(float delta)` method, the background texture is drawn on the screen:

```java
@Override
public void render(float delta) {
    ...
    // Begin the batch
    batch.begin();

    // Draw the background texture.
    batch.draw(backgroundTexture, 0, 0, viewportWidth, viewportHeight);

    // End the batch
    batch.end();
    ...
}
```

This section of the `render()` method first sets up the rendering batch, then draws the `backgroundTexture` covering the entire viewport, and finally concludes the batch.

