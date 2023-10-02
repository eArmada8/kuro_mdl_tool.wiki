# Transferring a costume from one character to another

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/00_01.png)

Tutorial time!  Today let's transfer Agnès' DLC swimsuit to Shizuna.  This tutorial will teach the basic principles of *weight transfer* as it applies to Trails through Daybreak / Kuro no Kiseki, and is how you transfer assets from one model to another.

You want to know how to get a model into Blender and through the unpack-repack process in the first place.  Please try [this tutorial](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial) at least once, then come back.  Also install the following two plugins: [blender_lock_groups_with_vgmap.py](https://github.com/eArmada8/misc_kiseki/raw/main/vgmaps/blender_lock_groups_with_vgmap.py) and [blender_delete_empty_vertex_groups.py](https://github.com/eArmada8/misc_kiseki/raw/main/vgmaps/blender_delete_empty_vertex_groups.py) (Right Click, Save As)

Please understand that this is an advanced skill and you should already know how to use Blender and make basic modifications; I recommend also learning how to make basic texture modifications although this is not strictly needed.  Also, I highly recommend understanding the basics of skeletal animation and weight transfer, or parts of this tutorial will seem like black magic and troubleshooting will be difficult.  If you've never watched ["3DMigoto Costume Mod Tutorial for Fairy Tail (PC)"](https://www.youtube.com/watch?v=z2nvJzkwHHQ) by Ikaros, watch it.

## Unpacking the models

First, [let's get the models we need](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#obtaining-and-decompiling-a-model).  I'm going to get Shizuna (chr5117.mdl), which I will refer to as the recipient model.  Next, I will get Agnès's swimsuit (chr5001_c56.mdl), which I will refer to as the donor model.

Put both chr5117.mdl and chr5001_c56.mdl into a folder with kuro_mdl_export_meshes.py and lib_fmtibvb.py.  In the address bar, type ```cmd``` and press Enter to open up the command prompt.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/01_01.png)

*Note: The following steps assumes you have kept the default setting of kuro_mdl_export_meshes.py.  Line 25 of kuro_mdl_export_meshes.py should read as:*  ```complete_vgmaps_default = False```

Unpack chr5001_c56.mdl *with partial vgmaps* by typing ```python kuro_mdl_export_meshes.py chr5001_c56.mdl``` into the command line.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/01_02.png)

Unpack chr5117.mdl *with complete vgmaps* by typing ```python kuro_mdl_export_meshes.py -c chr5001_c56.mdl``` into the command line.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/01_03.png)

*If line 25 of your copy of kuro_mdl_export_meshes.py is:*  ```complete_vgmaps_default = True``` *then the correct commands will be*  ```python kuro_mdl_export_meshes.py -p chr5001_c56.mdl``` *and*  ```python kuro_mdl_export_meshes.py chr5001_c56.mdl``` *instead.*

## Preparing the donor model for weight transfer

Let's examine Agnès (the donor model) first.  Her body has 9 submeshes, of which we only want to keep 4 - 2_mesh_body_c56_00.vb, 2_mesh_body_c56_01.vb, 2_mesh_body_c56_07.vb and 2_mesh_body_c56_08.vb.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_01.png)

[Delete any parts of the meshes that you do not intend to transfer](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#basic-mesh-modification).  I will be getting rid of the hair ribbon, and keeping Shizuna's hair ribbon instead.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_02.png)

Now we need to evaluate the weight groups, to make sure the donor model meshes are compatible with the recipient skeleton.  We will do this for each mesh.  *Weight groups are assignments that bind the vertices to nodes on the skeleton.  These assignments **must** be correct, or the GPU will not know where to put the vertex in 3D space.*

We will start with the swimsuit itself, 2_mesh_body_c56_00.vb.  We will be repeating all of these steps for every mesh we transfer.

Before scanning for missing groups, go ahead and delete any unneeded groups.  In object model, go to Object Data Properties (the upside down green triangle icon) on the side bar, vertex groups, and select Delete empty (unlocked) vertex groups (this is one of the plugins above).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_03.png)

Now, we will look for any vertex groups utilized by Agnès' swimsuit that is not available in Shizuna's skeleton.  Go to the same menu and select Lock groups using VGMap.  Select one of the recipient vgmaps *for the body mesh* from the backup folder - *if you used the -c option above then all the vgmaps should be identical.*  If not, you can select them all as I am doing here.  *Do not select the hair or shadow mesh maps!*
  
![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_04.png)

Looking through the list, almost every bone is available from Shizuna's skeleton, but LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, RightKosiHimo02, MuneRibon01 and MuneRibon02 are missing.  (These are physics bones, used for the swaying of the ribbons - they do not exist for Shizuna.)  We will have to remove those from the swimsuit model.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_05.png)

In order to remove the missing weight groups, we will have to transfer their assignments to bones that are present on Shizuna.  For the animation to proceed correctly, we will transfer these groups to the nearest common ancestor (which is usually the parent).  We need to examine the skeletons of the donor (Agnès) and recipient (Shizuna).

Run kuro_mdl_to_basic_gltf.py by typing ```python kuro_mdl_to_basic_gltf.py``` in the command line (or by double-clicking kuro_mdl_to_basic_gltf.py).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_06.png)

Import Agnès' glTF (chr5001_c56.glb) into Blender.  Looking at Agnès's skeleton, you can see that the parent of LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, and RightKosiHimo02 is Hips, and the parent of MuneRibon01 and MuneRibon02 is Spine2.  Shizuna has both Hips and Spine2 (as does every model).  *NOTE: Do not edit or work with the meshes in the gltf, you will be wasting your time!  Just use the gltf to see the skeleton!*

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_07.png)

Hide or delete the gltf model, you won't need it anymore.

This is our goal, moving the weight of LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, and RightKosiHimo02 to Hips, and moving the weight of MuneRibon01 and MuneRibon02 to Spine2.  Then we should be able to safely delete LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, RightKosiHimo02, MuneRibon01 and MuneRibon02.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_08.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_09.png)

Unlock all the weight groups.  In the sidebar, click Modifier Properties (the wrench icon), then Add Modifier, then Vertex Weight Mix.  Set A to the bone we keep (Hips), B to the bone we will delete (LeftKosiHimo01), set Vertex Set to VGroup A or B, set Mix Mode to Add.  Repeat for LeftKosiHimo02 (to Hips), RightKosiHimo01 (to Hips), RightKosiHimo02 (to Hips), MuneRibon01 (to Spine2) and MuneRibon02 (to Spine2).  Apply the modifiers (it is in the drop down menu next to the camera icon).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_10.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_11.png)

Check in weight paint mode to make sure that Hips and Spine2 have received the weight.  Now it is safe to delete the weight groups.  Delete LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, RightKosiHimo02, MuneRibon01 and MuneRibon02.

Repeat for each mesh you are transferring.  So I did this 4 times in total, for 2_mesh_body_c56_00.vb, 2_mesh_body_c56_01.vb, 2_mesh_body_c56_07.vb and 2_mesh_body_c56_08.vb.  (2_mesh_body_c56_01.vb and 2_mesh_body_c56_07.vb did not require any weight group removal at all, and 2_mesh_body_c56_08.vb required removal of Tai01.)

## Weight Transfer

Finally, once you have prepared your donor meshs, it is time to merge them into the recipient meshes.  You cannot skip this step!  Merging it into the recipient submeshes will rewrite the blend indices into the true vgmaps that the game uses, a process known as weight transfer.  (Right now the donor meshes are still using the bone palette from chr5001_c56.mdl.)

So far we have used the body vgmap from chr5001_c56.mdl, but remember the vgmaps are meaningless to Blender and to the game.  They only provide a map to the bone palette.  We will use meshes from Shizuna to rewrite the indices from Agnès, with a method I call "merge and delete."  We will push the meshes from Agnès into the meshes from Shizuna (each time creating a mesh with parts of each), then delete only the parts from Shizuna.

First let's plan out what we are deleting and what we are keeping from Shizuna (the recipient).  For the body mesh (2_mesh_bodyRe02), we will delete 0, 1, 7, 8, 9, and most of 6 (I want to keep the hair ribbon).  Since I am transplanting 4 meshes, I need to keep 4 of the 5 meshes that I had planned to delete.  (If you need to transplant more meshes than you have donors for, you can add meshes by duplicating existing meshes and then adding them to mesh_info.json.)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_01.png)

Since I will be completely transplanting materials from chr5001_c56.mdl, it does not matter which mesh I transfer where.  I ended up with the following plan:

```
Agnès submesh 0 -> Shizuna submesh 0
Agnès submesh 1 -> Shizuna submesh 1
Modify Shizuna submesh 6, keeping only the hair ribbon
Agnès submesh 7 -> Shizuna submesh 7
Delete Shizuna submesh 8
Agnès submesh 8 -> Shizuna submesh 9
```

*Why didn't I just use submesh 8 as the recipient?  I don't know.  It is a habit of mine to match body mesh to body mesh, which was required back in the 3DMigoto days.  Old habits die hard, but this is now completely unnecessary.*

Before moving on to weight transfer, we need to scale the model, since Agnès is shorter than Shizuna.  (We *could* do this after weight transfer - but scaling is easier and more accurate if both models are present.)  Select all four meshes at once (2_mesh_body_c56_00.vb, 2_mesh_body_c56_01.vb, 2_mesh_body_c56_07.vb and 2_mesh_body_c56_08.vb).  Object -> Transform -> Scale, then pull the mesh until neck lines up with the head.  Then apply your changes (Object -> Apply -> Scale).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_02.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_03.png)

*Note: Scaling is often an exercise in compromise.  I will do my best to make sure things like fingers, shoulders, etc line up as much as possible, to make the animations and scale look natural.*

Next, [Go ahead and first modify submesh 6, keeping only the hair ribbon](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#basic-mesh-modification).  [Delete submesh 8](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#basic-mesh-delete).

This time we will start with the body mesh.  Remember, we will perform weight transfer with all 4 donor meshes, so we will repeat these steps a total of 4 times.  Select the *donor* body mesh (2_mesh_body_c56_08.vb) in object mode.

*Optional:* As a precaution, I like to make sure all the weights are properly normalized before proceeding.  Go into Weight Paint mode, and run Weight menu -> Normalize All.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_04.png)

Go into edit mode on your newly-made submesh (donor) and Select None.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_05.png)

Now select the *recipient* body mesh (2_mesh_bodyRe02_09.vb) in object mode.  Go into edit mode and Select All.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_06.png)

Now in object mode, select the donor mesh (click) then select the recipient mesh (shift-click, or ctrl-click if you use the outliner window in the upper right).  Press Ctrl-J.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_07.png)

There should only be one mesh now, and it should have the name of the recipient mesh (very important this is not reversed!!!).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_08.png)

You can see that 2_mesh_bodyRe02_09.vb is present, but 2_mesh_body_c56_08 is gone. ***Be absolutely sure you merged in the correct direction! A->B is NOT the same as B->A!***

Go into edit mode, and the vertices / polygons you want to delete should be selected.  Delete them, leaving behind the vertices / polygons you want to keep.  (It does not matter if you are in vertex, edge or face mode as long as you DO NOT CHANGE MODES before deleting.)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_09.png)

The mesh now has correct blend indices and thus is using the correct bone palette.  Export your mesh.  File menu -> Export -> 3DMigoto raw buffers (.vb + .ib) Overwrite the original 2_mesh_bodyRe02_09.vb. (I recommend backing up your files first.)

Repeat for all your other meshes.  Here I repeated the above steps for 2_mesh_body_c56_00.vb -> 2_mesh_bodyRe02_00.vb, 2_mesh_body_c56_01.vb -> 2_mesh_bodyRe02_01.vb, and 2_mesh_body_c56_07.vb -> 2_mesh_bodyRe02_07.vb.

This is an excellent time to check your work.  There is still a decent amount of tutorial left, but none of it matters if you cannot get your weights correct.  Therefore it would be prudent to load the model into game now to check your weights.  [Repack your model and load it in-game](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#re-compiling-the-model).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_10.png)

We will still need to properly bond the neck to the head and fix all the materials including textures, but the weight transfer was successful!  *If your weight transfer is not successful, do not attempt to keep going.  Go back, fix your meshes, then return.*

## Connecting the recipient and donor meshes

Next, let's connect the body to the head.

I plan to keep the shape of Shizuna's head (2_mesh_bodyRe02_04.vb) so I will only move vertices from the body (2_mesh_bodyRe02_09.vb). Be sure to turn on [Snap To Vertex](https://docs.blender.org/manual/en/latest/editors/3dview/controls/snapping.html).  Move the vertices at the edge of mesh 9 to connect to mesh 4.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_01.png)

When moving vertices, I happened to find that there were many disconnected vertices (probably for custom normal vectors).  Because of these, moving the vertices resulted in a terrible appearance of the neck.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_02.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_03.png)

So I selected the upper neck in Face select mode, and Used merge by distance (Mesh menu -> Merge -> By Distance) which removed all the extra vertices and allowed me to move the vertices properly.  *Note: This is not a common scenario.  Use merge by distance judiciously, and be sure to evaluate your results in Object mode to see if you have made things better or worse!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_04.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_05.png)

Now we can move all the vertices properly.  Use Mirror X (Topology Mirror) in the upper right of the 3D Viewport in Edit Mode, to save yourself half the work!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_06.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_07.png)

We will now duplicate the vertex weights from the donor head mesh (2_mesh_bodyRe02_04.vb) to the recipient neck mesh (2_mesh_bodyRe02_09.vb).  If the vertices at head and the neck have differing weights, then they will move separately when the model is animated (since the weights tell the GPU how much to move each vertex when the skeleton is posed).  Thus, the head and neck will come apart, which we definitely do not want.

There is more than one way to do this - this is the fastest way I have found.  I am going to make all the changes to the neck, since that is the donor.  I will not be changing the head.

We need the head to be temporarily part of the neck / body mesh.  Duplicate the head (Object Mode -> Object Menu -> Duplicate Objects, or Shift-D).  Hide the original head.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_08.png)

Move the duplicate head upward a bit, so that there is an obvious gap between the head and the neck.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_09.png)

Go into Object mode.  Click on the head (in the layout, not in the outliner), then ctrl-click on the neck.  The head should be outlined in red, the neck in orange.  Join the meshes.  (Object Mode -> Object Menu -> Join, or Ctrl-J).  Be sure you joined the head to the neck, and *not* the neck to the head!  (Order matters!)  In the outliner, only the name of the neck/body mesh should remain, *not* the name of the duplicated head.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_10.png)

Go into Edit mode, then vertex select mode.  Here I selected a vertex, and I can see the vertex weights are Spine2 0.028838, Head 0.910207 and ago 0.060955.  That means this vertex will move 3% from the influence of the Spine2 bone, 91% from the influence of the Head bone, and 6% from the influence of the ago bone.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_11.png)

Ctrl-click on the vertex that it *should* match on the head.  Notice that this vertex has 0.027072 on Spine 2, 0.048983 on Neck, 0.866722 on Head and 0.057223 on ago.  Very close, but different enough that the head will disconnect from the neck in animation!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_12.png)

Unforunately Neck is missing from the vertex on the neck (ironic!).  We can add it.  Select the lower vertex that you want to add a group to, select Neck from the group list on the right, and press Assign.  Now you can copy the weights correctly!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_13.png)

Conversely, you will sometimes find that the vertex on the donor mesh (neck) will have a vertex group that isn't on the corresponding vertex of the recipient mesh (head).  Press the X button next to that group to remove it from that vertex.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_14.png)

Once you have the right groups, click on the donor mesh vertex, then ctrl-click on the recipient mesh vertex.  Press the Copy button, right below the weight values (next to Normalize).  *When you Ctrl-click on vertices, it selects multiple vertices.  When you press copy, the weights of the most recent vertex are copied to all the others selected.  Note that this does not work when the two objects are separate meshes for some reason, even if they are being edited together.  You have to duplicate the head!)*

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_15.png)

Sometimes when you select a vertex, you'll notice that not all the edges running to that vertex light up (see the red arrow pointing at the edge that is not lit up).  That means there are two or more vertices in the same location.  *This is from a different tutorial - remember for Shizuna, I merged all the vertices by distance, so there are no duplicate vertices!  But as I said before, most time you will not want to merge by distance, so you will need to do this.*

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_09.png)

Go into X-Ray mode (Alt Z), and use Circle Select (Press C) to select all the vertices at the same time.  (Notice in the picture below, now that edge on the right is lit up.)  Ctrl-click on the upper vertex, and copy the weights.

![](https://github.com/eArmada8/ed8pkg2gltf/blob/main/doc/transfer_tutorial_img/03_10.png)

Finally, when you are done, delete the duplicate head.  You don't want that in the final model.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/04_16.png)

## Copying materials from the donor model (textures and shaders)

Be sure to read my detailed discussion on materials [here](https://github.com/eArmada8/kuro_mdl_tool/wiki/Modifying-materials-(textures-and-shaders))).

Now we need to edit the metadata and assign the materials.

First, let's find out which materials we want to copy.  In Agnès's mesh_info (chr5001_c56/mesh_info.json), we can see that the four meshes we copied use ```"cloth_white"```, ```"rim_pale"```, ```"metal"``` and ```"body_skin"```.  (The entry for 2_mesh_body_c56_00.vb, for example, is the 3rd mesh (2_ - JSON starts at 0), named mesh_body_c56, 1st submesh (_00 - JSON starts at 0).  So look for ```"name": "mesh_body_c56"```, ```primitives```, ```"id_referenceonly": 0```, ```material```.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/05_01.png)

*Summary of materials:*

```
2_mesh_body_c56_00.vb: cloth_white
2_mesh_body_c56_01.vb: rim_pale
2_mesh_body_c56_07.vb: metal
2_mesh_body_c56_08.vb: body_skin
```

Open up Agnès's material_info (chr5001_c56/material_info.json), and copy out the sections ```"cloth_white"```, ```"rim_pale"```, ```"metal"``` and ```"body_skin"```.  Paste them onto the end of Shizuna's material_info (chr5117/material_info.json).  Since ```"metal"``` and ```"body_skin"``` already exist in Shizuna’s models, rename the new ones to ```"metal2"``` and ```"body_skin2"```.

*Note: Be very careful with commas!  I am using Notepad++, but if you are new to editing JSON, I HIGHLY recommend using a dedicated JSON editor like jsoneditoronline.org.  If you mess up even a single comma or bracket, python will reject your JSON and your build will fail!*

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/05_02.png)

I also [changed the shade](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#basic-texture-replacement) of the swimsuit a bit, making it silver.  You can download my modified texture here: [shizuna_c56_03_a.dds](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/shizuna_c56_03_a.dds).

Update ```"cloth_white"``` to use the new texture.

```
    {
        "id_referenceonly": 12,
        "material_name": "cloth_white",
        "shader_name": "chr_cloth",
        "str3": "chr_cloth",
        "textures": [
            {
                "texture_image_name": "shizuna_c56_03_a",
                "texture_slot": 0,
                "wrapS": 1,
                "wrapT": 0
            },
```

We have added material entries to Shizuna's list of materials, but we still need to assign them to the meshes, or the meshes will just use the old materials instead.  Open up Shizuna's mesh_info (chr5117/mesh_info.json).  Assign ```"cloth_white"```, ```"rim_pale"```, ```"metal2"``` and ```"body_skin2"``` to 2_mesh_bodyRe02_00, 2_mesh_bodyRe02_01, 2_mesh_bodyRe02_07, and 2_mesh_bodyRe02_09, respectively.  (Again, for 2_mesh_bodyRe02_00.vb for example, go to ```"name": "mesh_bodyRe02"```, ```primitives```, ```"id_referenceonly": 0```, ```material```.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/05_03.png)

*Summary of changes:*

```
2_mesh_bodyRe02_00.vb: cloth_white
2_mesh_bodyRe02_01.vb: rim_pale
2_mesh_bodyRe02_07.vb: metal2
2_mesh_bodyRe02_09.vb: body_skin2
```

You do not need to delete the old materials (although you may, if you wish).  As of Kuro MDL Tools 1.5.2, the importer will pack in only the assigned materials and will ignore the rest.

Pack and test your new model.  If all went well, you have a new mod!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/06_01.png)