# Custom Lasers and lighting

So you want to know how to make thoes cool lasers in the map's you see like SOT or others, well if so you would be in the right place however I should say this is more on the advanced side of things and will take time to learn.

## __Making your lasers__

So just like representing a cube in blender how we learned above this time we are representing a laser instead of a cube, __HOWEVER__ this will not show up in game unless you accturally light it!!!

Now that thats out the way lets get started!
So in the script you should see a section that looks like this!

```ts
let blenderEnvLasers = new BlenderEnvironment(ENV.BTS.SOLID_LASER.SCALE, ENV.BTS.SOLID_LASER.ANCHOR, ENV.BTS.SOLID_LASER.ID, LOOKUP.REGEX);

blenderEnvLasers.animate([
    ["ScuffedWallsTrack", time, duration],
])
```

This is your function that you will use for the lasers and just like the cube you can use .static or .animate or both! Now keep in mind you can also use tracks to assin the lasers within your model without having to make a seperate file for your lasers, if you're interested in that click [here]() but for now we will do it how we would with the cube.

So the first thing you will want to do is make your lasers in your blender model now keep in mind what you have in blender will show up exactly in game down to scale and position!

An example of how the lasers should look can be seen below!

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/envL.png" width="350" height="250" />
<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/envL2.png" width="350" height="250" />

After you have made your lasers you're going to want to make a seperate blender folder and copy **ONLY** your lasers into that file and delete the lasers in the main environment file and then export the file you have the lasers into your map folder. Keep in mind that this should only be preformed if you're using the funtion .animate or .static by itself without using the track method.

Once you are sure you have the laser file in your map folder you're going to want to do the same thing you did with your cube, example can be seen below:

```ruby
0:ModelToWall
  Path:FileName.dae
  Track:ModelTrack
  type:3
```

Now in your remapper script in your `blenderEnvLasers.animate`function you're going to want to type out the nessesary filds witch is explained above in the template but as a reminder for .animate its `["SWtrack", time, duration]` and for .static its `static("SWtrack)`. If you now save and don't have any errors then congrats you just made your first lasers and now we can move an to accturally lighting them!

## **Lighting Your Lasers**

For lighting your lasers it going to be a bit more difficult but if you follow along carfully then that should't be a problem!

So the first thing you're going to want to do is play your level and locate your latest log found in your beat saber folders, mine is `C:\Users\loopy\Desktop\BeatSaber\Logs` and in your logs folder you should find a file that says `_latest.log` and then open it, I would recommend opening it with VSC but it doesn't matter.

Now that you have your logs open you're going to want to press `Ctrl + F` and in the prompt type laser. You should see something that looks like this!

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/LightID.png" width="430" height="250" />

What I have squared in blue is each of your lasers that you will be lighting and what I have circled in blue is the light ID you will use in chromapper! Now that you know this we can move onto the next step.

Now open chromapper and go into your map, once your in your map make a lighting event and select it and press `Ctrl + N` and that should open whats called the node edditor which is like a mini VSC where you edit the code of the lighting event! Now in the node editor your going to want to replicate what you see in the picture below and where it says "_LightID" : 21 is where you type what I circled in blue and you will repeat this for every laser you have! And that should be it! go ahead and load in game and see if it works, if not go back and make sure you did everything correctly.

<img src="https://github.com/Loopymtb/NoodleMappingGuide/blob/main/Images/LightIDD.png" width="380" height="250" />