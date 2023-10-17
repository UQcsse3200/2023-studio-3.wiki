# UI-Testing
Creating unit tests for UI elements is inefficient as most of them do not have many functions to mock. Most of these elements display objects using tables and `AddComponent` methods.

So to overcome this we approach manual testing of such elements. This involves going through each and every task in the code to ensure that the elements are working as intended.

Some of the general guidelines we followed to ensure testing are:

* Images do not stretch beyond the screen size.
* Images that fill up spaces are not stretched so much that they lose clarity(eg. backgrounds), or in other words, ensure image resolution is appropriate for the case.
* Buttons should not overlap each other.
* Buttons should do what they are actually intended for.
* Images and buttons show up at the intended places.
* Ensuring additions to the game do not ruin visual aesthetics. 
* Maintaining a similar theme across all elements used.

These general guidelines helped us verify that everything was working as intended.

# UI-Screens
Making these guidelines the standard we got the following result for each external UI screen:

## MainMenuScreen
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/8b4d9e5b-bd05-4e7b-9925-3345d134d342)
* Background appears in place.
* Sprites of celestial bodies appear in place.
* Background & sprite remain in sync even after resolution change and minimising and maximising. 
* Buttons appear in place and work as intended. 

## LevelSelectScreen
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/5511992e-c192-45c9-8b5b-9896b93b3ee8)
* Background appears in place.
* Sprites of planets (levels) appear in place.
* Background & sprite remain in sync even after resolution change and minimising and maximising. 
* Unlocked planets are clikable.
* Planet description & borders comes up when mouse is hovered over them.
* To verify level lock mechanism, win & lose conditions were modified in `MainGameScreen`, to trigger one of these conditions, and therefore trigger one of `WinningScreen`, `NextLevelScreen` and `LoosingScreen`, as soon as the level was clicked. This also proved to be a time effective approach.

## SettingsScreen
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/2313a0a9-8cc5-49d6-a0fd-1dc9cebd830a)
* Background appears in place.
* Background remain in sync even after resolution change and minimising and maximising. 
* Buttons appear in place and work as intended. 

## WinScreen(level)
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140461576/ed793baf-0baf-4930-9cf7-07bf1eab0cbf)
* Background image shows up as intended
* Buttons placement is correct and works properly

## WinScreen(Overall)
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140461576/66bb52bb-2259-427e-bc79-cc7988edd5bc)
* Background image shows up as intended
* Buttons placement is correct and works properly

## LooseScreen
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140461576/0eb910b7-24ab-4653-b433-dda4046d19b8)

* Background image show up as intended
* Buttons placement is correct and works properly

## LoadingScreen
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/f85905a5-79f4-4780-aab9-205e79a6729d)

* Text animation shows as intended.
* Background image is in place.

## StoryScreen
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/3307c728-e3c4-4f7e-9015-f46fa397dfe2)

* All images show up as intended.
* Text on each image shows up in place.
* Buttons(Continue, Skip) appear in place and work as intended.


## HelpScreen:
### GameDescriptionScreen
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/781b091b-f43f-45ed-ab3a-cecb8d528a11)

* Game intro description text appears in place.
* All four images of engineers, Towers, Aliens and currency appear in place.
* Text accompanying the images appears in place.
* All 4 buttons (Tutorial, Back, Mobs, HowToPlay) Appear in place and work as intended.
* Background appears in place.

### Tutorial
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/8fdaaae8-0298-401e-abf3-c69dfe6542d8)

* Game component descriptions appear in place.
* All Buttons(Continue, Continue, Back) appear in place and work as intended.
* Towers can be placed when the mobs are paused as intended.
* Elements match the main game as intended.

### HowToPlay
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/36560c15-c3bb-4928-871b-1689eddba22b)

* Game component description image appears in place.
* Background appears in place.
* Buttons (up, back) appear in place and work as intended.

### MobsDescription
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/5e135ab8-4829-4403-b9ea-3dc5470af0bd)

* Background appears in place.
* Images of Mobs appear in place.
* Text accompanying each mobimage appears in place.  
* Buttons(Left, Back, Tower, BossMob) appear in place and work as intended. 

### BossMobDescription
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/f83d0aa6-96ec-4242-9330-419bab1d4a14)

* Background appears in place.
* Images of BossMobs appear in place.
* Text accompanying each image appears in place.  
* Buttons(Up, Back) appear in place and work as intended. 

### TowerDescription
![image](https://github.com/UQcsse3200/2023-studio-3/assets/140365709/1c9b7da6-8384-4d75-9ff0-e78e52167dc0)

* Background appears in place.
* Images of Towers appear in place.
* Text accompanying each image appears in place.  
* Buttons(left, Back) appear in place and work as intended. 




