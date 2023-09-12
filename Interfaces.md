# Team : 6

## ### BUILDINGS PLACEMENT :

The buildings are designed as obstacles positioned so that there is a moment of response time left for the player to control the game along with having the health of the in-game player on check

Building : 1

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/a9765fbf-8d44-494d-b358-b8e3a20bf924)

Building: 2

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/3a751782-ab57-4ab9-8225-43a0308226c2)

Walls are also a defensive obstacle that favours the user with accordance to the response time in game

Wall: 1

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/b9427edb-10a6-47f4-b2d8-1c52921bb593)

Functions and methods used to deploy these into the source code :

1. createWallTower()
2. createWeaponTower()
3. spawnBaseTower();
   spawnWeaponTower();
   //spawnWallTower();
4. createBaseTower()
 


## Start menu Logo

![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/521dcd0f-8dc5-4b49-9daf-2945e843be3f)

The final picture after colour-coordinating the options and background:
![WhatsApp Image 2023-08-29 at 14 32 00](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/50ae7961-3d75-417e-8ce4-1d46f41b3e3d)

* The color used in the background is : #0x809930FF.


** Drag and drop **

class used to implement this feature : GameAreaDisplay
Functions used to implement this : Mouse input functions

![WhatsApp Image 2023-09-12 at 13 41 50](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/efc29fea-60c0-492e-8f2a-9f0e9458d73b)
![WhatsApp Image 2023-09-12 at 13 42 12](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/2953946c-1751-4fd8-9d54-7c811ef834b0)
![WhatsApp Image 2023-09-12 at 13 42 39](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/a59f0f08-0b39-4656-b26c-cb83b7755386)

**Game over popup**
class used to implement this feature : PlayerStatsDisplay
Function used to implement this : showGameOverPopup()

*private void showGameOverPopup() {
    // Create a Dialog pop-up for game over.
    Dialog gameOverDialog = new Dialog("Game Over", skin);

    // Add a label with the game over message.
    gameOverDialog.text("Your health reached 0. The game is over.");

    // Add a button to restart the game or exit.
    TextButton restartButton = new TextButton("Restart", skin);
    TextButton exitButton = new TextButton("Exit", skin);

    restartButton.addListener(new ClickListener() {
      @Override
      public void clicked(InputEvent event, float x, float y) {
        // Reset the player's health to 100.
        CombatStatsComponent combatStats = entity.getComponent(CombatStatsComponent.class);
        combatStats.setHealth(100);
        // Update the UI to reflect the new health value.
        updatePlayerHealthUI(combatStats.getHealth());
      }
    });


    exitButton.addListener(new ClickListener() {
      @Override
      public void clicked(InputEvent event, float x, float y) {
        // Handle exiting the game (e.g., return to the main menu or close the app).
        // You can use Gdx.app.exit() to close the app gracefully.
        Gdx.app.exit();
      }
    });
*
**Skin selected : 
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140939713/0dd71ef9-30be-4fcd-b339-ec33e07f0d62)
