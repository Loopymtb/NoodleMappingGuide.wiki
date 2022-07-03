![](https://github.com/Loopymtb/NoodleMappingGuild/blob/main/Images/ScuffedWalls.jpg)
___

# Welcome to Getting Started With Scuffed Walls
Scuffed Walls is an amazing tool used to help develop noodle maps with very little to no coding knowledge!

Note: _I would highly recommend using Scuffed Walls rather than JS if you have no prior coding knowledge since it's a text-based editor._

Everything that I'm going to discuss here will all be documented in the SW documentation found -> [here](https://github.com/thelightdesigner/ScuffedWalls). The only thing I'm going to do differently is explained step by step how and what to do with scuffed walls and explain the most common issues.

___

# Scuffed Walls Setup

To start with the setup please install the latest version of scuffed walls [here](https://github.com/thelightdesigner/ScuffedWalls/releases) and install .Net [here.](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)  To use this tool you should have completed all of your mapping done in either chromapper or MMA2 either one will work(Chromapper recommended).

Next, make sure you pick an IDE (Integrated Development Environment) that's best for you, 
(Note: This will be used to write and edit your code during the processes of noodle mapping!)

The community largely uses [Visual Studio Code](https://code.visualstudio.com), as it's a very good and customizable IDE. I would personally recommend using this, as it is much easier to view your code compared to using notepad.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/VSC.png" width="380" height="250" />

Once done if you have your map completely finished and ready to go then your going to want to drag and drop your song folder (found in your custom WIP folder) into scuffed walls. Keep in mind that this procedure should only be performed once and then after that you should be opening scuffed walls within your map folder as shown in the video below.

![](https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/SCBHj.gif)

When open you should see an Import to your difficulties (As seen in the picture below) your going to want to choose the difficulty you want all your noodle mapping done. You can view your options in the ScuffedWalls window, and you'll want to press the number that your difficulty is tied to and press Enter.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/Import.PNG" width="490" height="100" />

There are three options that will appear after that you have the option of pressing `Y` or `N`:

* `AutoImport Map? (writes an import statement for created backup file) (y/n):` Pressing `Y` here will take your existing map and add all of the notes, walls, and lights back. It will also store your previous map in a version of your difficulty labeled `DifficultyName_Old.dat` If you press `N`, you will instead be given a blank map. **THIS WILL DELETE YOUR MAP IF YOU PRESS `N`, SO PLEASE BACK UP YOUR MAP BEFORE CHOOSING THIS OPTION!!**
* `Create a Backup of SW History? (backs up.SW file on each save) (y/n):` Pressing `Y` here will create backups of your code as you save and continue to modify the code. Pressing `N` does not make those backups.
* `Clear Console on Refresh? (y/n):` Pressing `Y` here clears out all of the previous data in the ScuffedWalls window, clearing all the old text every time you save. Pressing `N` here keeps that old text and just continues the file underneath that.

Once you have finished selecting all of those options, you should see something like this!

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/SW.PNG" width="380" height="100" />

If all steps were completed right a new file should have been created named "difficulty.sw" so for me it would be "ExpertPlusLawless_ScuffedWalls.sw" You're going to then want to open the .sw file with your IDE you chose in the beginning, for me I'm going to be using VSC but any IDE should work. Once opened, you should see something that looks like this:

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/Setup.PNG" width="390" height="250" />

This is were you will be doing all your coding for noodle! To learn how and what to do look below!
___

# Chroma/Noodle Properties Syntax

Everything you see here will and can be used with your scuffed walls functions! I would highly recommend looking over everything here because you will be using these properties for everything you do in noodle!

First I will explain what the common variables mean:

* `x` Means left and right (- left, + right)
* `y` Means up and down (- down, + up)
* `z` Means forward and backward (- backward, + forward)
* `t` Means time. Time for an object begins at `t=0`, and ends at `t=1`. To change how long `t` is, you will need to change the `duration`.
* `e` Means easing. you can find all the supported easings [here](https://easings.net). on the scuffed walls docs, it will be with `?` next to it because it is optional. not applying any easing will cause the animation to be linear. (easings can add a lot of touch and polish so choose wisely)
* `d` Means dissolve. `0` is completely invisible and `1` is completely visible.
* `s` Means spline. As you can see in the picture below, it connects keyframes smoothly. **Currently, the only supported spline is `"splineCatmullRom"`. only works on position and rotation**.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/splinevslinear.png" width="380" height="250" />


__Notes and Obstacle Properties__

* `NJSOffset: number (decimal)` "This will affect the note speed."
* `NJS: number (decimal)` "This will also affect the note speed."
* `Interactable: true/false` "This will make it so you can't feel or interact with a note, bomb, or wall."

* `Fake:true/false` "This will make it so the note/wall will not be treated like a note/wall. This generally helps with loading a map as well as making it less laggy when playing."

* `Position: [x,y]`
* `Rotation: [x,y,z] or number (decimal)` "Rotation is based around [global positioning](https://github.com/Aeroluna/Heck/wiki/AnimationProperties#_rotation).
* `LocalRotation: [x,y,z]` "This will rotate based around a corner of the object, the front bottom left to be precise."

__Note Properties__

* `CutDirection:0-8 (Number)` "This will change the direction of your arrow."
* `DisableNoteGravity: true/false` "When true, notes will no longer do their animation where they float up."
* `DisableNoteLook: true/false` "When true, notes will no longer rotate towards the player."

__Obstacles Properties__

* `Scale: [x,y,z]` "This will determine the size of of your note/wall."

__Tracks Properties__

* `Track: Trackname, the name could be anything you want` "This can be used to animate the player, notes, walls, and more! Commonly, it can be used to animate several objects at once."

* `AnimateDefinitePosition: [x,y,z,t,"e"?]` "Using this you can animate a position of an object similar to how a keyframe works. DefinitePosition controls the **absolute** position of an object, meaning that the `x`,`y` and `z` provided are ***exactly where the object will be.***"

* `AnimatePosition: [x,y,z,t,"e"?]` "Using this you can animate a position of an object similar to how a keyframe works. **Position is based off of its normal position and movement, meaning the note or wall will still move towards the player**."
* `AnimateDissolve: [d,t,"e"?]` "Using this you can dissolve a note or wall."
* `AnimateDissolveArrow: [d,t,"e"?]` "Using this you can dissolve **only** the arrow of any note."
* `AnimateColor: [r,g,b,a,t,"e"?]` "Using this you can animate the color of an object."
* `AnimateRotation: [x,y,z,t,"e"?]` "Using this you can animate the `Rotation` of an object."
* `AnimateLocalRotation: [x,y,z,t,"e"?]` "Using this you can animate the `LocalRotation` of an object."
* `AnimateScale: [x,y,z,t,"e"?]` "Using this you can animate the size of your object"
* `AnimateInteractable:[i,t]` "Using this you can choose when an object is interactable, meaning when it can be touched/cut by a player."
* `AnimateTime:[t,t,"e"?]` "This can be used to modify when certain time values happen for a note or wall. Generally this should be avoided, and instead use `duration` and other properties to control the flow of time for an object."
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

# Scuffed Walls Functions

A function is what you use in noodle to tell the game what to do and when to do it. You can use functions to create new objects such as Walls or Notes, or you can change existing parts of a map such as AppendWalls, AnimateTrack, or Environment. An example of a function can be found below:

```
5:TextToWall
  Path:font.dae
  line:BeatSaber
  thicc:12
  size:0.1
  position:[0,2]
```
The function seen above spawns the text "BeatSaber" at beat 5 of your map/song

So now that you should have a basic understanding of what a function is lets get started with all the amazing functions you can use in all your maps!

Here is a list of all the Scuffed Walls functions!

* AppendWalls
* AppendNotes
* AppendEvents
* [TextToWall](https://github.com/Loopymtb/NoodleMappingGuide/wiki/Scuffed-Walls#text-to-wall)
* [ModelToWall](https://github.com/Loopymtb/NoodleMappingGuide/wiki/Scuffed-Walls#modeltowall)
* Environment
* Blackout
* Import
* Run
* Wall
* Note
* AnimateTrack
* AssignPathAnimation
* AssignPlayerToTrack
* ParentTrack
* PointDefinition
* ImageToWall


___

# ModelToWall

## What is it?

Model To Wall is an amazing tool used to create amazing effects with walls, notes, and bombs through blender. Some examples can be seen below:

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/mwneh.jpg" width="150" height="150"/>
<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/mwt.jpg" width="150" height="150" />
<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/mwtr.jpg" width="150" height="150" />

Thanks to sands for awesome pictures

## __How it works?__

Using the default cube in blender you can make awesome model's that convert to walls in game. __HOWEVER__ keep in mind this only works with the __DEFAULT__ cube that spawns in when you open blender and you can also copy and paste the cube by right clicking it and clicking copy/paste, You can also animate and resize the cube in anyway you want as longs as the mesh doesn't change.

This is what the default cube looks like!

<img src="https://github.com/Loopymtb/NoodleMappingGuild/blob/main/Images/Blender.PNG" width="200" height="200" />

## __Changing Wall Color__

Using this method you can also change the color of the walls you want to appear in game that are represented by your model! To do this your going to want to change the materials color found in the image below:

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/Mat.png" width="180" height="260" />

Next your going to want to click `new` as seen in picture below, this will make a new material for you selected object.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/NewMat.png" width="200" height="170" />

After that your going to want to click `Surface` and that should open a drop down menu where you should see something that says `Base Color` as seen in the image below, click on that and changing that color will change the color of the object you have selected and the color of the wall in game.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/Basecolor.png" width="180" height="190" />

## __Animating Your Walls__

You can also animate your walls using blender keyframing! However I'm not going to explain how to Keyframe in this guide but if you want an amazing youtube tutorial on how to then one can be found [here.](https://www.youtube.com/watch?v=LP9FIMuFLwg)

However, once you are done animating it is required to bake your animations so ModelToWall can understand it properly. If you don't know how to bake an animation, you can find out [here](https://github.com/Loopymtb/NoodleMappingGuide/raw/main/Images/mwneh.jpg)


## __Importing Your Model__

Once you have finished your amazing model and your ready to finally import it your going to want to follow these steps!

In the top right corner you should see something that says `File`, go ahead and click on that and where it says `Export` click on that too, after that it should bring up a pop up with all your export settings.

__(THIS IS VERY IMPORTANT)__ Now that you have the pop up open your going to want to make sure you have these exact settings as seen in the image below __(MAKE SURE YOU DO THIS EVERYTIME YOU EXPORT)__ If everything looks right then go ahead and export you model.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/Export.PNG" width="200" height="130" />

Once you have completed everything your going to want to head back into your IDE and this is where your functions are going to come in handy. For more info on functions click [here.]()

With model to wall your going to want to use the function `ModelToWall` and with that you can use any of these [properties.](https://github.com/Loopymtb/NoodleMappingGuide/wiki/Scuffed-Walls#chromanoodle-properties-syntax) An example can be seen below:

```js
0:ModelToWall
  path:Model.dae
  duration:70
  alpha:-5
  thicc:12
```
What this does is it will tell the game at beat 0 to spawn your model with a duration of 70, an alpha of -5, and it will set the thickness to 12. And that's pretty much it! if everything worked fine then you shouldn't see any errors in the scuffed walls console.

# Text To Wall

Text to wall is a tool used for creating, you guessed it, text! This can be used in your maps to create some amazing lyrics and enhance the experirence of your maps! Some examples of TXT can be seen below:

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/txt.jpg" width="170" height="90"/>
<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/txt2.jpg" width="170" height="90" />
<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/txt5.jpg" width="170" height="90" />

With Text To Wall your going to want to use the function `TextToWall` and with that you can use any of these [properties.](https://github.com/Loopymtb/NoodleMappingGuide/wiki/Scuffed-Walls#chromanoodle-properties-syntax) An example can be seen below:

```js
0:TextToWall
  path:font.dae
  line:Hello Map
  letting:2
  size:0.1
  animatedefiniteposition:[-5,10,20,0],[5,10,20,1]
```
What this example does is tell the game to spawn the text "Hello map" at beat 0 and then the text is animated using `animatedefiniteposition` from -5 to the left to 5 to the right

## Some basic properties you should know:

* `path:` this is used to pick the font you want, all fonts can be found here. then after `path: type out the name of the .dae font you downloaded`

* `line:` This is what you would want your text to say (Can say anything you want!)

* `letting:` This is the spacing between letters

* `Any` of these [properties](https://github.com/Loopymtb/NoodleMappingGuide/wiki/Scuffed-Walls#chromanoodle-properties-syntax) can also be used

And that's pretty much it! For any help please visit Loopymtb#7958 or the noodle extensions discord server.