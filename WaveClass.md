# Introduction
The `WaveClass` is used to handle individual waves during a level. It checks what entities are contained in a wave and counts how many mobs there are.

## UML Diagram
![Waves UML](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/dc7c939d-4c4d-4a8b-a785-b99be0514a28)

## Sequence Diagram
![Sprint3_Sequence](https://github.com/UQcsse3200/2023-studio-3/assets/128758122/e5676735-17a7-43c6-b317-1818453b6945)

## Methods

### entitiesToWave()
This method converts a HashMap of mobs with their quantities to a list which can be used for spawning. For example, if a wave has four xenos and five fireworms, four xenos and five fireworms will be added to the list. This list is then shuffled so that the mobs spawn in a randomised order.

### getSize()
This method returns the size of an individual wave. In other words, this is the total number of mobs which are spawned in that wave.

### getMobs()
This method returns the internal list storing the mobs and their order for the wave.

# Testing Plan