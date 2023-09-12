# Introduction
The Losing-Screen provides the user a menu for when a lose-game event has been triggered, which is when the engineer count drops to 0. You have the option of exiting the game, going back to main menu, or starting again.
<div>
<img src='https://github.com/UQcsse3200/2023-studio-3/assets/89724672/f355f8d3-0ecc-40f7-b762-e7308ab7eaf9' width='1000' >
</div>

# Development
The lose screen is set when a lose-event occurs. As a lose-event was not implemented during implementation, a lose button was constructed using 'class MainGameLoseDisplay' which listens for a a click and creates a 'lose' event.
`addActors()` method:
```java
private void addActors() {
    table = new Table();
    table.top().right();
    table.setFillParent(true);

    TextButton mainMenuBtn = new TextButton("Lose", skin);

    // Triggers an event when the button is pressed.
    mainMenuBtn.addListener(
            new ChangeListener() {
                @Override
                public void changed(ChangeEvent changeEvent, Actor actor) {
                    logger.debug("Lose button clicked");
                    entity.getEvents().trigger("lose");
                }
            });

    table.add(mainMenuBtn).padTop(-100).padBottom(-500);

    stage.addActor(table);
}
```
From this, an 'onLose()' method is made in 'class MainGameActions' which switches the screen to the Lose-Screen if the 'lose' event is triggered.
'onLose() method:'
```java
private void onLose() {
    logger.info("Losing");
    game.setScreen(GdxGame.ScreenType.LOSING_SCREEN);
}
```
## Test Plan
Due to the state of UI, it cannot be directly JUNIT/mockito tested. Here is a test plan for the screen.
- [x] Background appears
- [x] Display text correctly displays and animates
- [x] Buttons appear in correct positions 
- [x] When clicking each button, they go to their allocated locations

3 manual tests were conducted and there were no bugs.