# Constants
Before we we change any map properties, we need to learn Constants. Constants makes it easier to call common values we use a lot, like:
- Map Settings
- Note Rotations
- Lighting Events
- [Much much more!](https://github.com/Swifter1243/ReMapper/blob/master/src/constants.ts)

Constants can be used for values as variables, or inputs for functions, I will go over an example below.

**LMAO CONSTANTS ARE NOW REDUNDANT FOR MAP PROPERTIES, I WILL INSERT ANOTHER HERE LATER THAT ACTUALLY INCLUDES CONSTANTS**

# Changing Map Properties

## Changing Requirements
If you play the EXPORT difficulty on the tutorial map I gave you, you might not see any Chroma lighting like in the IMPORT difficulty. If you do see Chroma lighting, that's great! But to make sure we have Chroma and Noodle Extensions as requirements on our map we enter this code after we declare our `map` variable:
```ts
map.require("Chroma", true);
map.require("Noodle Extensions", true);
```
When you type one quotation mark you will be able to see a list of requirements you can chose from, the only ones here for now are Chroma and Noodle Extensions.

Now if the Chroma lights weren't working before, now they should be! And if it still says Chroma as a _suggestion_ you can just put in `map.suggest("Chroma", false);` and save the code. After you've saved it you can delete that, it just makes the map look cleaner.

## Changing Settings
Sometimes we want settings to be on or off for the best player experience, we can do this by using `settings` to pick and choose what options we want to enable or disable. After you press the period after the `settings` you can see a list of all the possible settings you can choose.
```ts
map.settings.screenDistortion = true;
map.settings.maxShockwaveParticles = 0;
map.settings.mirrorQuality = "HIGH";
```
There are many more settings you can play around with, you can check them out [here.](https://github.com/Swifter1243/ReMapper/blob/master/src/constants.ts#L68)
