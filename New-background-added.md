# New Background Added

## Code Explanation

The code snippet provided demonstrates how to create a new background for your game using a `TiledMap`. The background is loaded based on the selected level or planet, and a grass layer is also added.

```java
private TiledMap createForestDemoTiles(GridPoint2 tileSize, TextureRegion grass) {
    TiledMap tiledMap = new TiledMap();

    // Create a background layer
    TiledMapTileLayer backgroundLayer = new TiledMapTileLayer(20, 8, tileSize.x, tileSize.y);
    TextureRegion backgroundTextureRegion;

    switch (selectedLevel) {
        case 0: // Desert
            backgroundTextureRegion = new TextureRegion(ServiceLocator.getResourceService().getAsset("images/desert_bg.png", Texture.class));
            break;
        case 1: // Ice
            backgroundTextureRegion = new TextureRegion(ServiceLocator.getResourceService().getAsset("images/ice_bg.png", Texture.class));
            break;
        case 2: // Lava
            backgroundTextureRegion = new TextureRegion(ServiceLocator.getResourceService().getAsset("images/lava_bg.png", Texture.class));
            break;
        default:
            // Use a default background for other levels or planets
            backgroundTextureRegion = new TextureRegion(ServiceLocator.getResourceService().getAsset("images/desert_bg.png", Texture.class));
            break;
    }

    // Create a single cell for the entire background image
    Cell cell = new Cell();
    cell.setTile(new StaticTiledMapTile(backgroundTextureRegion));
    backgroundLayer.setCell(0, 0, cell);

    tiledMap.getLayers().add(backgroundLayer);

    // Create a grass layer
    TerrainTile grassTile = new TerrainTile(grass);
    TiledMapTileLayer grassLayer = new TiledMapTileLayer(20, 8, tileSize.x, tileSize.y);
    fillTiles(grassLayer, new GridPoint2(20, 8), grassTile);
    tiledMap.getLayers().add(grassLayer);
    
    // Return the created TiledMap
    return tiledMap;
}
```

This code creates a background layer and a grass layer for your game using the LibGDX framework. The background is chosen based on the `selectedLevel`, and a default background is used for other levels or planets. The grass layer is filled with tiles using the `fillTiles` method.

