# In-Game Tower Build Menu

## Introduction

The In-Game Tower Build Menu allows the player to make use of the defensive towers selected in the Turret Select Screen prior to starting the level. The player selects one of the towers, and provided there is sufficient currency to 'buy' the tower, the player can attempt to place the tower. Tower placement is also conditional on the chosen tile being empty of existing towers, engineers or mobs.
Tower selection is done via the `CurrencyService`, in which the tower type to be bought will be 'set' and the appropriate currency decrement can occur when a tower is bought. Input handling is performed in a `BuildInputComponent` which parses mouse click locations and performs the appropriate tower setting and instantiates towers in the GameArea.

## The Menu

The menu takes the form of five buttons arranged in a row at the top of the screen, and labeled with the tower names that were selected by the player

![image](https://github.com/UQcsse3200/2023-studio-3/assets/111224176/334c4f84-11ab-40ed-8d0e-0e67a30b8506)

If the player did not select towers in the pre-game turret select screen, the build menu will be populated with a default set of tower types, which are defined in `UIElementsDisplay.java` in the `addActors()` method

```
TowerType[] defaultTowers = {
                TowerType.TNT,
                TowerType.DROID,
                TowerType.INCOME,
                TowerType.WALL,
                TowerType.WEAPON
        };
```

Each of the buttons in `UIElementsDisplay` has an associated listener. When a button is clicked, the towerType is toggled in `CurrencyService`. Any subsequent mouse clicks on unoccupied tiles in the map area will cause an attempt at instantiating the selected tower. If the tile is not occupied by a mob, tower or engineer, and if the scrap balance is sufficient, a new tower entity will be created and registered with the `EntityService`, resulting in the tower spawning at the selected location. The cost of the tower is then decremented from the balance, and the currency display is updated to suit.

![build_menu](https://github.com/UQcsse3200/2023-studio-3/assets/111224176/7efed445-581e-4965-9bb1-38109cb71c58)


## UML Diagram
The following UML diagram represents class structure of the BuildInputComponent

![Screenshot 2023-10-03 122254](https://github.com/UQcsse3200/2023-studio-3/assets/90083703/4e9c9f01-2870-4fd2-960f-a5ad3f549707)