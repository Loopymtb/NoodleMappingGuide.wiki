![](https://github.com/Loopymtb/NoodleMappingGuild/blob/main/Images/ScuffedWalls.jpg)
___

# Welcome to Getting Started With Scuffed Walls
Scuffed Walls is an amazing tool used to help develope noodle maps with very little to no coding knowledge!

Note: _I would highly recommend using Scuffed Walls rather then JS if you have no prior coding knowledge._

Everything that I'm going to discuss here will all be documented in the SW documentation found -> [here.](https://github.com/thelightdesigner/ScuffedWalls) The only thing I'm going to do differently is explain step by step on how and what to do with scuffed walls and explain the most common issues.

___

# Scuffed Walls Setup

To start with the setup please install the latest version of scuffed walls [here](https://github.com/thelightdesigner/ScuffedWalls/releases) and install .Net [here.](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)  To use this tool you should have completed all of your mapping done in either chromapper or MMA2 either one will work.

Next, make sure you pick an IDE (Integrated Development Environment) that's best for you, 
(Note: This will be used to write and edit your code during the processes of noodle mapping!)

The community largely uses [Visual Studio Code](https://code.visualstudio.com), as it's a very good and customizable IDE. I would personally recommend using this, as it is much easier to view your code compared to using notepad.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/VSC.png" width="380" height="250" />

Once done if you have your map completely finished and ready to go then your going to want to drag and drop your song folder (found in your custom WIP folder) into scuffed walls. Keep in mind that this procedure should only be performed once and then after that you should be opening scuffed walls within your map folder as shown in the video below.

![](https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/SCBHj.gif)

When open you should see a Import to your difficulties (As seen in picture below) your going to want to choose the difficulty you want all your noodle mapping done in. You can view your options in the ScuffedWalls window, and you'll want to press the number that your difficulty is tied to and press Enter.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/Import.PNG" width="490" height="100" />

There are three options that will appear after that you have the option of pressing `Y` or `N` to:

* `AutoImport Map? (writes an import statement for created backup file) (y/n):` Pressing `Y` here will take your existing map and add all of the notes, walls and lights back. It will also store your previous map in a version of your difficulty labelled `DifficultyName_Old.dat` If you press `N`, you will instead be given a blank map. **THIS WILL DELETE YOUR MAP IF YOU PRESS `N`, SO PLEASE BACK UP YOUR MAP BEFORE CHOOSING THIS OPTION!!**
* `Create a Backup of SW History? (backs up .SW file on each save) (y/n):` Pressing `Y` here will create backups of your code as you save and continue to modify the code. Pressing `N` does not make those backups.
* `Clear Console on Refresh? (y/n):` Pressing `Y` here clears out all of the previous data in the ScuffedWalls window, clearing all the old text every time you save. Pressing `N` here keeps that old text and just continues the file underneath that.

Once you have finished selecting all of those options, you should see something like this!

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/SW.PNG" width="380" height="100" />

If all steps were completed right a new file should of been created named "difficulty.sw" so for me it would be "ExpertPlusLawless_ScuffedWalls.sw" Your going to then want to open the .sw file with your IDE you chose in the biggning, for me im going to be using VSC but any IDE should work. Once oppened you should see something that looks like this

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/Setup.PNG" width="390" height="250" />

This is were you will be doing all your coding for noodle! To learn how and what to do look below!

___

# Chroma/Noodle Properties Syntax

Everything you see here will and can be used with your scuffed walls functions! I would highly recommend looking over everything here because you will be using these properties for everything you do in noodle!

Fist I should probably explain what the veriables mean:

* `X` Means left and right
* `Y` Means up and down
* `Z` Means foward and backwards
* `T` Means time
* `E` Means [easings](https://easings.net)
* `D` Means duration

Keep in mind that your `time` is only between 0-1

__Notes and Obstacle Properties__

* `NJSOffset: number (decimal)` "This will effect the note speed"
* `NJS: number (decimal)` "This will also effecr the note speed"
* `Interactable: true/false` "This will make it so you can't feel or interact with a note, bomb, or wall"

* `Fake: true/false` "This will make it so the note/wall will not be treated like a note/wall"

* `Position: [x,y]`
* `Rotation: [x,y,z] or number (decimal)`
* `LocalRotation: [x,y,z]` "This will choose a corner of the wall/note to rotate around"

__Note Properties__

* `CutDirection: number (decimal)` "This will change the direction of your arrow"
* `DisableNoteGravity: true/false` "When true, notes will no longer do their animation where they float up

* `DisableNoteLook: true/false` "When true, notes will no longer rotate towards the player"

__Obstacles Properties__

* `Scale: [x,y,z]` "This will determine your size of of your note/wall"

__Tracks Properties__

* `Track: Tackname, the name could be anything you want` "This can be used to animate the player, notes, walls, and more!

* `AnimateDefinitePosition: [x,y,z,t,"e"?]` "Using this you can animate a position of an object similar to how a keyframe works"

* `AnimatePosition: [x,y,z,t,"e"?]` "Using this you can animate a position of an object similar to how a keyframe works"
* `AnimateDissolve: [d,t,"e"?]` "When using this you can dissolve a note or wall"
* `AnimateDissolveArrow: [d,t,"e"?]` "Using this you can dissolve the arrow of any note"
* `AnimateColor: [r,g,b,a,t,"e"?]` "Using this you can literally just animate the color"
* `AnimateRotation: [x,y,z,t,"e"?]` "Using this you can animate how and where you want an object to rotate"
* `AnimateLocalRotation: [x,y,z,t,"e"?]` "Using this you can animate how and where you want an object to rotate around a corner of an object"
* `AnimateScale: [x,y,z,t,"e"?]` "Using this you can animate the size of your object"
* `AnimateInteractable:[i,t]`
* `AnimateTime:[t,t,"e"?]`
* `AnimateHeight: [v,t,"e"?]`
* `AnimateAttenuation: [v,t,"e"?]`
* `AnimateStartY: [v,t,"e"?]`
* `AnimateOffset: [v,t,"e"?]`

# Other Properties

__Chroma Properties__

* `Color: [r,g,b,a] (0-1)`
* `DisableSpawnEffect: true/false`
* `CPropID: number (integer)`
* `CLightID: number (integer)`
* `CGradientDuration: number (decimal)`
* `CgradientStartColor: [r,g,b,a?]`
* `CgradientEndColor: [r,g,b,a?]`
* `CgradientEasing: string`
* `CLockPosition: true/false`
* `CPreciseSpeed: number (decimal)`
* `CDirection: number (integer)`
* `CNameFilter: string`
* `CReset: true/false`
* `CStep: number (decimal)`
* `CProp: number (decimal)`
* `CSpeed: number (decimal)`
* `CCounterSpin: true/false`
___

<img src="https://github.com/Loopymtb/NoodleMappingGuild/blob/main/Images/beat-saber-screen-02-ps4-en-27nov18.jpg" width="530" height="140" />

## What is it?

Model To Wall is an amazing tool used to create amazing effects with walls, notes, and bombs through blender. Some examples can be seen below:

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/mwneh.jpg" width="100" height="100" />
<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/mwt.jpg" width="100" height="100" />
<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/mwtr.jpg" width="100" height="100" />

Thanks to sands for awsome pictures

## How it works?

Using the default cube in blender you can make awesome model's that convert to walls in game. __HOWEVER__ keep in mind this only works with the __DEFAULT__ that spawns in when you open blender and you can also copy and paste the cube by right clicking it and clicking copy/paste

This is what the default cube looks like!

<img src="https://github.com/Loopymtb/NoodleMappingGuild/blob/main/Images/Blender.PNG" width="200" height="200" />