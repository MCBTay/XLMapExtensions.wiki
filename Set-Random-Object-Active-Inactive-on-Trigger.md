## Description
This allows you to place as many game objects as you like onto a trigger and it will randomly "Set Active" one of those GameObjects. Also works in reverse, if you wanted to randomly turn of a game object. This is useful for randomizing locations of GameObjects. 

**Example:** You have 3 objects to collect. place those 3 objects into an empty game object. Duplicate the game object and move the objects to be collected to new locations. do this as many times as you like. Turn off all the active empty GameObjects. Drag these game objects into the "Set Random Object Active" component. This will then set active one empty GameObjects at random. Meaning when the player plays the challenge, the objects to be collected are in a different location from the last time they played to map, adding longevity to the challenges

## Properties
- **Game Objects** - The list of game objects up for selection to be set as active/inactive.
- **Active** - Defaults to `true`.  This is the value passed to the game object for active.  If you'd instead like to set objects to inactive, uncheck this checkbox.

![image](https://user-images.githubusercontent.com/1085747/159531780-61f2ed92-a0c6-4944-b5c1-acb763ed4d10.png)
