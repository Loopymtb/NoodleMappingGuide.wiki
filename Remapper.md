# Custom Environment

before reading: This guide will mostly mention cubes in blender but you can use any primitive shape you want(just don't edit the meshes excluding position, rotation, and scale of the whole object).

If you are just getting started with remapper and need a better explanation of what it does and how to install it click [here](https://github.com/Loopymtb/NoodleMappingGuide/wiki/Getting-Started-with-ReMapper)

## __Setting up the code__

Now there are many different ways to do this but I'm going to be showing you how to set up a basic model with geometry pieces.

Go ahead and download the template script [here](https://github.com/Loopymtb/NoodleMappingGuide/blob/main/script.ts) and scroll down to you see something like this...

```ts
scene.addPrimaryGroups(
  "Cube", // Material Name
  new Geometry("Cube", { // What geometry object type we want to use
    _shader: "Standard", // The shader of the material
    _color: [0, 0, 0], // The color of the material
    // Other properties can also go here
  }),
);
```
This is your function that's telling blender what is represented by a cube or other object. In the example above its spawning in the shape "Cube" with the material name "Cube" and with the "standard" shader which is what you're probably used to seeing and also uses the color black. If you would like to see how to use other shapes make sure to check out nasafrasa's geo guide [here](https://github.com/Nasafrasa/ReMapperTutorials/wiki/Templates#blender-geometry-template). Now that you know what that code does let's move onto...

## __Setting Up Your Model In Blender__

When you're making your model in blender there are always 2 things to note, 1. NEVER EVER CHANGE THE MESH OF A PRIMITIVE SHAPE!!!!!!! 2. Try not to go over 2,400 cubes or you will start to see lag!(still need to do some testing because the new geometry is less laggy than an environment piece)

After you are done with you'r model you're going to want to give every cube a material name corresponding to your code. For example, if you had "Cube" as the material name in your code then every object in blender with the material name Cube will be spawned in with your geometry type.

To make a material for a cube click "Material Properties" in your sidebar and click "new" at the top. See the picture below for better example ->

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/materialname.png" width="240" height="350" />

To give the material a name simply double-click the material and type in the name you want! Make sure every cube has the SAME material name as in your code, it can't be "cube.001" or anything like that. If you followed these steps carefully we should be able to move onto the next step!

## __Exporting Your Model__

Once your model is correctly setup with all the cubes having the SAME material name you're going to want to install remapper exporter found [here.](https://github.com/Swifter1243/ReMapper-Blender-Exporter) After you have successfully installed remapper exporter you're going to want to locate "File > Save As" and save your model to your MAPPING folder and NOWHERE ELSE!! Next, make sure you select all or none of your cubes and type in the name of your file into the exporter as seen below.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/MyModel.PNG" width="240" height="150" />

Next click export and that should create a .remmodel file in your mapping folder.

Next, go back into your template and look for the code that looks like this >

```ts
scene.animate([
    ["Example", 0],
]);
```
What this is doing is telling the game which file to spawn in and when > ["ModelFileName", Time, Duration] You can also do this with .static explained in the template.

After that save and your environment should appear in game!!!
If you have any questions DM me at Loopymtb#7958 or join the noodle extensions community found [here!](https://discord.gg/BDMXFG7y3W)

___

# Custom Lasers and lighting

So you want to know how to make those cool lasers in the maps you see like SOT or others, well if so you would be in the right place however I should say this is more on the advanced side of things and will take time to learn.

## __Making your lasers__

For our lasers we do the exact same thing we did for our environment but with a different const and only works for certain environment (for this example we will be using BTS), __HOWEVER__ keep in mind that this will not show up in game unless you actually light it!!!

Now that that's out the way let's get started!
So in the template you should see a section that looks like this!

```ts
scene.addPrimaryGroups(
    "Laser",
    new Environment(ENV.BTS.SOLID_LASER.ID, "Regex"),
    ENV.BTS.SOLID_LASER.SCALE,
    ENV.BTS.SOLID_LASER.ANCHOR,
  );
```

This is your function that you will use for the lasers and just like the cube you can use .static or .animate or both! Here its telling blender that anything with the material name "Laser" will be turned into a laser.

Example of how your lasers should look in blender below!

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/envL.png" width="350" height="250" />
<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/envL2.png" width="350" height="250" />

After you have made your lasers you're going to want to click the export button with remapper exporter just like you did before in the environment section but with the lasers now in your file. Once you are sure every laser in blender has the name "Laser" or whatever you have it set as go ahead and save and then we can move onto the next step!

## **Lighting Your Lasers**

For lighting your lasers it going to be a bit more difficult but if you follow along carefully then that shouldn't be a problem!

So the first thing you're going to want to do is play your level and locate your latest log found in your beat saber folders, mine is `C:\Users\loopy\Desktop\BeatSaber\Logs` and in your logs folder you should find a file that says `_latest.log` and then open it, I would recommend opening it with VSC but it doesn't matter.

Now that you have your logs open you're going to want to press `Ctrl + F` and in the prompt type laser. You should see something that looks like this!

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/LightID.png" width="430" height="250" />

What I have squared in blue is each of your lasers that you will be lighting and what I have circled in blue is the light ID you will use in chromapper! Now that you know this we can move onto the next step.

Now open chromapper and go into your map, once your in your map make a lighting event and select it and press `Ctrl + N` and that should open what's called the node editor which is like a mini VSC where you edit the code of the lighting event! Now in the node editor you're going to want to replicate what you see in the picture below and where it says "_LightID" : 21 is where you type what I circled in blue and you will repeat this for every laser you have! And that should be it! go ahead and load in game and see if it works, if not go back and make sure you did everything correctly.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/LightIDD.png" width="380" height="250" />