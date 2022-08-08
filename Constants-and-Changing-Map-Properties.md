### This Page is still **Incomplete!**
I am still working on finishing this tutorial, so wait a bit for the finished product.

# Constants
Before we we change any map properties, we need to learn Constants. Constants makes it easier to call common values we use a lot, like:
- Map Settings
- Note Rotations
- Lighting Events
- [Much much more!](https://github.com/Swifter1243/ReMapper/blob/master/src/constants.ts)

Constants can be used for values as variables, or inputs for functions, I will go over an example below.

# Changing Map Properties

## Changing Requirements
If you play the EXPORT difficulty on the tutorial map I gave you, you might not see any Chroma lighting like in the IMPORT difficulty. If you do see Chroma lighting, that's great! But to make sure we have Chroma and Noodle Extensions as requirements on our map we enter this code after we declare our `map` variable:
```ts
map.require(MODS.CHROMA, true);
map.require(MODS.NOODLE_EXTENSIONS, true);
```
Now you may notice that this won't work, so we have to import the `MODS` class from ReMapper. Go back to the previous page if you need a refresher on how to add classes to our code. 

I used `MODS.CHROMA` instead of `"Chroma"` for an example of how you would use Constants in your code. This is kind of a bad example since it's not hard to remember Chroma, but either way works.

Now if the Chroma lights weren't working before, now they should be! And if it still says Chroma as a _suggestion_ you can just put in `map.suggest(MODS.CHROMA, false);` and save the code. After you've saved it you can delete that, it just makes the map look cleaner.

## Changing Settings
Sometimes we want settings to be on or off for the best player experience, we can do this by using the `setSetting();` function to set the settings we want to set. Example:
```ts
// Make sure to install the "SETTINGS" class!
map.setSetting(SETTINGS.SCREEN_DISTORTION, true);
map.setSetting(SETTINGS.MAX_SHOCKWAVE_PARTICLES, 0);
map.setSetting(SETTINGS.MIRROR_QUALITY.VALUE, SETTINGS.MIRROR_QUALITY.HIGH);
```
There are many more settings you can play around with, you can check them out [here.](https://github.com/Swifter1243/ReMapper/blob/master/src/constants.ts#L74)

## Using Setting Presets
You can also use setting presets for certain types of maps!
```ts
// Make sure to install the "PRESET" class!
map.settings = PRESET.CHROMA_SETTINGS;
map.settings = PRESET.MODCHART_SETTINGS;
```
- [What Chroma settings do](https://github.com/Swifter1243/ReMapper/blob/master/src/constants.ts#L178)
- [What Modchart settings do](https://github.com/Swifter1243/ReMapper/blob/master/src/constants.ts#L158)