# Introduction
The EngineerInputComponent is the input component that is responsible for handling all input relating to the Engineer entity.  
This component is initialised in the MainGameScreen and is registered with the InputService.

# Current Functionality
Currently the component detects touchDown and for a keyPress on 'p'. 
- When a touchDown is detected on an engineer (and it is has not already been selected) - it gets selected
- If that engineer has been selected - it gets deselected
- If that engineer has been selected and the move button clicked - a click on any space on the grid will cause the engineer to move to that space

- If the key 'p' is pressed, the selected engineer will shoot

This is accomplished using private methods in the Component
```
manualShoot();
moveEngineer(cursorPosition);
```

# Extending
To add more detection of inputs to the Engineer, the related function in the parent InputComponent class will need to be overridden.  
For example: to do something when a key is released 
```
@Override
public boolean keyUp(int keyCode) {
    // add functionality
}
```

# Test Plan
The test plan for the input component is as follows:
- [x] When an engineer is clicked, the outline and engineer menu shows up
- [x] After an engineer is selected and the Move button is clicked, and a place on the screen is clicked, the engineer moves to that spot
- [x] After an engineer is selected pressing 'p' makes the engineer shoot

# UML
See [Here](https://github.com/UQcsse3200/2023-studio-3/wiki/Engineers#uml)
> Input Component covered in Engineers UML