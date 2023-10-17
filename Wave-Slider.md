# Description
The wave slider is a bar that displays the total progress made on that planet. It visualizes the mobs killed so far (green) and the remaining mobs (red) separated by a slider.
![image](https://github.com/UQcsse3200/2023-studio-3/assets/65392157/413f3e83-0204-4aa0-ac07-800e18796e23)

# Functionality
The slider is displayed using a ```LevelProgressBar``` class that extends the ```ProgressBar``` class from libGdx. The variable size for either side of the bar is achieved using a resizable rectangle created by ```getColoredDrawable```.
The mechanism is carried out by the ```public ProgressBar (float min, float max, float stepSize, boolean vertical, ProgressBarStyle style)``` constructor, which continuously polls the mob count to update as soon as a mob is killed.