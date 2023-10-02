

### Function: hoverHighlight() in TerrainComponent

**Purpose**: The `hoverHighlight()` function is used to highlight the tile that the mouse is currently hovering over in a tiled map.

**Implementation**:

1. It first gets the current mouse position and unprojects it based on the camera to get the tile's coordinates on the map.
    ```java
    Vector3 mousePos = new Vector3(Gdx.input.getX(), Gdx.input.getY(), 0);
    camera.unproject(mousePos);
    ```
2. It then calculates the tile's x and y index by dividing the mouse's position by the tile size.
    ```java
    int tileX = (int) (mousePos.x / tileSize);
    int tileY = (int) (mousePos.y / tileSize);
    ```
3. It retrieves the tile at the specified x and y index from the map's first layer.
    ```java
    final TiledMapTileLayer tileLayer = (TiledMapTileLayer) tiledMap.getLayers().get(0);
    TiledMapTileLayer.Cell currentCell = tileLayer.getCell(tileX, tileY);
    ```
4. If there was a previously hovered tile and it's different from the current tile, it restores the original texture of the previously hovered tile.
    ```java
    if (lastHoveredCell != null && lastHoveredCell != currentCell && originalRegion != null) {
      lastHoveredCell.getTile().setTextureRegion(originalRegion);
    }
    ```
5. If the currently hovered tile is different from the last hovered tile, it changes its texture to a highlighted texture.
    ```java
    if (currentCell != null && currentCell != lastHoveredCell) {
      originalRegion = currentCell.getTile().getTextureRegion();

      ResourceService resourceService = ServiceLocator.getResourceService();
      Texture texture = resourceService.getAsset("images/highlight_tile.png", Texture.class);
      currentCell.getTile().setTextureRegion(new TextureRegion(texture));
    }
    ```
6. The last hovered tile is then updated to the current tile.
    ```java
    lastHoveredCell = currentCell;
    ```

This function is invoked during rendering within the `draw()` method to continuously update the tile's texture based on the mouse hover position.

### Associated Code:

```java
@Override
public void draw(SpriteBatch batch) {
  tiledMapRenderer.setView(camera);
  hoverHighlight();
  tiledMapRenderer.render();
}
```

The above `draw()` method sets the view of the `tiledMapRenderer` based on the camera, calls the `hoverHighlight()` function to highlight the tile that the mouse is currently hovering over, and then renders the map.

---

### Test Plan:

The Tile Highlighting feature has been tested according to [Tile Highlighting Test](Tile-Highlighting-Test)

**Note**: For anyone updating or working with this function, make sure you have the required dependencies and assets like "images/highlight_tile.png" available.

