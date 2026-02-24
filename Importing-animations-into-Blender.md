### Importing animations into Blender

Blender's glTF import tool a little idiosyncratic, which means there are a few steps to getting animations into Blender successfully.  Also, as far as I can tell, there is no easy way to merge a model and an animation for that model in Blender, so we will use my included tool for this step.

You want to know how to get a model into Blender and through the unpack-repack process in the first place.  Please try [this tutorial](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial) at least once (the unpack and repack steps), then come back.

Please note that this is *not* a tutorial on 3D animation in Blender - I am not an animator and I do not know how to animate.  This is a tutorial on how to get animations into and out of Blender, and back into the game.  Please consult other tutorials on animating in Blender.

## Decompiling and preparing the animations

- Grab the animation file you would like to edit.  I am going to edit Agnès' dash animation, chr5001_mot_dash.mdl.  Also grab the base model for your character; in my case this would be chr5001.mdl.

- Run kuro_mdl_to_basic_gltf.py by double-clicking the script and it will unpack your model and animation and convert them to .glb format.  (A second filetype, .metadata, will be created for each .glb; this file has the list of locators and can be directly edited.)

- If you were to import the animations as is, you would only find a pose and key frames.  You can animate this way, but it would be much easier with the model present.  (Particularly because you cannot allow Blender to orient the bones - [more on this later](#correctly-importing-gltf-models-into-blender).)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_01.png)

*Left: The animation as-is.  Right: The animation, merged with the model.*

*If you want to see textures, then also [copy over the images](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#obtaining-and-decompiling-a-model), put them in a `textures` folder and convert them to .png files.

## Correctly importing glTF models into Blender

- Import the model and animations into Blender.  Be sure to set Bone Direction to `Blender (best for re-importing)`, or the animation and model will no longer be compatible with each other (or the game).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_02.png)

*Note:* In the screenshot above, I am importing both the model and the animation at the same time, which you will generally never do if you want to export assets and insert them back into the game.  Always import separately so that you can control the order of operations.  Import the asset you want to modify ***FIRST***.  If you want to modify the model, and are using the animation to check your weight-painting, then import the model first.  If you want to alter the animation (and are using the model to guide your animating), then import your animation first.  Blender will automatically rename parts of the model past the first model, which we do not want.

Here you can see both the model (in bind pose) and the animation.  In Object Mode, select the model first by clicking on its armature (`Up_Point`) in the Outliner, then primary select the animation by Ctrl-clicking on its root node (`world.001`).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_03.png)

*Note: You can see how Blender has renamed the `world` node to `world.001` because it was imported second.*

Link the model to the animation. (Object menu -> Link/Transfer Data -> Link Animation, or press `Ctrl-L`)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_04.png)

## Finding the animation in Blender

To find the animation, first select it in the Outliner.  Make sure it is not hidden.  In the Timeline (by default at the bottom of the workspace), turn OFF `Only Keyframes from Selected Channels` in the View menu.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_05.png)

On the Timeline editor, zoom out until you see the animation (mouse wheel scroll).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_06.png)

If you set the starting frame to 640 and the ending frame to 656 for this animation (the start and end of the animation, as seen as the diamonds on the timeline), then pressing the play button will cause the animation to loop smoothly.

## Removing the animation

If you were using the animation to guide your weight painting and are ready to remove it, follow the instructions in this following section.

First clear the animation.  In Object Mode, select the animation data *under the model armature* and right click, then choose Clear Animation Data.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_07.png)

Go into Pose Mode, and select all the bones.  (Select menu -> All, or press `A`)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_08.png)

Clear the transform.  (Pose menu -> Clear Transform -> All)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_09.png)

You can see the model is no longer animated, and is back into bind pose.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_10.png)

Remove the animation (`world.001` in our example).  [Delete the animation and do a recursive cleanup](https://github.com/eArmada8/kuro_mdl_tool/wiki/Transferring-a-costume-from-one-character-to-another#deleting-the-donor-armature).

## Compiling the animation

If instead you were changing the animation, you will want to remove the model.  (Hopefully you remembered to import the animation before the model - therefore the *animation* is `world` and the *model* is `world.001`.)

Select the model (`world.001`), and [delete and do a recursive cleanup](https://github.com/eArmada8/kuro_mdl_tool/wiki/Transferring-a-costume-from-one-character-to-another#deleting-the-donor-armature).

Export your animation as .glb and overwrite the original.  Run kuro_mdl_import_animation.py.  

```
python kuro_mdl_import_animation.py
```

- Note that Kuro animations use the bind pose as the skeleton, rather than the initial pose of the animation. This is not an issue if you are editing animations extracted from Kuro, but will be an issue if you attempt to import animations from elsewhere (Cold Steel uses the initial pose, for example). See [this tutorial](https://github.com/Trails-Research-Group/Doc/blob/main/tutorials/Import-custom-models-to-Kuro-no-Kiseki.md#setting-the-bind-pose-when-exporting) on how to change your animation to use the bind pose as skeleton.

- Note that you *may* need to update ani script with your new start and stop times.  This is beyond the scope of this tutorial; please visit the [Trails Research Group](https://github.com/Trails-Research-Group#calvard-series) for more information.  (All of my research has shown that this is not an issue.)

- Place your new animation .mdl file in the correct folder (see [the basic tutorial](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#re-compiling-the-model)).  If everything went well, your animation should play in-game!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/ani_tutorial_img/01_11.png)

## (Older method) Merging the animation and the model

Since I learned how to link the animation to the model, there is not as much purpose to merging the animation and model into a single .glb file.  The method still exists, and may be useful to some.

Place kuro_merge_model_into_animations.py into the folder with the model and animations, and double click the script.  This script will insert all the model data into each animation (notice that the resultant file size of each animation will be substantially larger).  *NOTE:  Like all my tools, I actually recommend running ```python kuro_merge_model_into_animations.py``` from the command line so that you can see error messages.*

Again, import into Blender with Bone Direction set to `Blender (best for re-importing)`.  Make the edits you need to make, and when you are ready to push your changes back into the game, export as .glb.

As above, run kuro_mdl_import_animation.py. It will ignore the model inside your .glb and export only the skeleton and animation data; you do not need to remove the model prior to compile.