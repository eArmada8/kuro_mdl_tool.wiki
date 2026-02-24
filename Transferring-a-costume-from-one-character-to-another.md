# Transferring a costume from one character to another

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/00_01.png)

Tutorial time!  Today let's transfer Agnès' DLC swimsuit to Shizuna.  This tutorial will teach the basic principles of *weight transfer* as it applies to Trails through Daybreak / Kuro no Kiseki, and is how you transfer assets from one model to another.  This tutorial will also use the glTF tools; we will not be dealing with raw buffers (.fmt/.ib/.vb - discussed in the [basic modding tutorial](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial)) until the final steps.

You want to know how to get a model into Blender and through the unpack-repack process in the first place.  Please try [this tutorial](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial) at least once, then come back.  Also install the following two plugins: [blender_lock_groups_with_vgmap.py](https://github.com/eArmada8/misc_kiseki/raw/main/vgmaps/blender_lock_groups_with_vgmap.py) and [blender_delete_empty_vertex_groups.py](https://github.com/eArmada8/misc_kiseki/raw/main/vgmaps/blender_delete_empty_vertex_groups.py) (Right Click, Save As)

Please understand that this is an advanced skill and you should already know how to use Blender and make basic modifications; I recommend also learning how to make basic texture modifications although this is not strictly needed.  Also, I highly recommend understanding the basics of skeletal animation and weight transfer, or parts of this tutorial will seem like black magic and troubleshooting will be difficult.  If you've never watched ["3DMigoto Costume Mod Tutorial for Fairy Tail (PC)"](https://www.youtube.com/watch?v=z2nvJzkwHHQ) by Ikaros, watch it.

## Unpacking the models

First, [let's get the models we need](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#obtaining-and-decompiling-a-model).  I'm going to get Shizuna (chr5117.mdl), which I will refer to as the recipient model.  Next, I will get Agnès' swimsuit (chr5001_c56.mdl), which I will refer to as the donor model.

Put both chr5117.mdl and chr5001_c56.mdl into a folder with kuro_gltf_to_meshes.py, kuro_mdl_export_meshes.py, kuro_mdl_import_meshes.py, kuro_mdl_to_basic_gltf.py and lib_fmtibvb.py.

*OPTIONAL:* I recommend using the command line to execute all the python commands, so you can see if there are error messages.  You will have needed to installed Python with the `Add python.exe to PATH` option when installing.  In the address bar, type `cmd` and press Enter to open up the command prompt.  (This is an old screenshot, kuro_gltf_to_meshes.py is missing but we will need it.)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/01_01.png)

Create .glb models by double-clicking kuro_mdl_to_basic_gltf.py or by typing `python kuro_mdl_to_basic_gltf.py chr5001_c56.mdl` and `python kuro_mdl_to_basic_gltf.py chr5117.mdl` into the command line.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/01_02.png)

We will also need the vertex group mapping (and material files), so we should also export the models using kuro_mdl_export_model.py.  Create .glb models by double-clicking kuro_mdl_export_model.py or by typing `python kuro_mdl_export_model.py chr5001_c56.mdl` and `python kuro_mdl_export_model.py chr5117.mdl` into the command line.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/01_02.png)

## Preparing the donor model for weight transfer

Let's examine Agnès (the donor model) first.  Open Blender and import chr5001_c56.glb first.  Be sure to *always* use Bone Direction to `Blender (best for re-importing)` when importing any .glb model that you intend to export again, [or the armature (skeleton) will be ruined](https://github.com/eArmada8/kuro_mdl_tool/wiki/Manipulating-the-skeleton#note-about-weight-painting-vs-modifying-the-skeleton).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_01.png)

Hide everything except her body.  Notice that it is all in a single mesh, but in the Object Materials sidebar tab (right side of the screenshot, accessed by the red checkerboard sphere icon), you can see multiple materials (`cloth_white`, `rim_pale`, etc).  These material assignments define the various submeshes.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_02.png)

First, we already know we don't want any part of the model that is not in this mesh, so we should remove everything else.  Select her body in Object Mode, then detach it from her armature (Object menu -> Parent -> Clear and Keep Transformation, or press `Alt-P`).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_03.png)

Go into the Object Modifiers sidebar tab (accessed by the blue wrench icon), and delete the Armature modifier.  (Hover over the modifier and press `X`, or click the X button.)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_04.png)

*NOTE: Using Clear and Keep Transformation (vs Clear), and then removing the Armature modifier, is not important in this very specific tutorial where we have not posed the model before clearing parentage.  However, when porting models from another game where the bind pose (a.k.a. T-pose) is different (*e.g.* Ys to Kuro), you will want use Pose mode to align the armatures.  If you try to keep the transformation as you clear the parentage but forget not remove the armature modifier, the model will snap back to the original bind pose as soon as you delete the armature or clear the vertex groups.  Thus, adherence to these steps is a good habit to develop.*

## Deleting the donor armature

*NOTE: The following steps to delete the armature and perform a clean-up can be delayed until later in the tutorial, because we will be examining the armature for bone relations.  But for completeness sake, the instructions are here.*

You can now see that the body is separated from the model armature.  In the Outliner, right-click the base node--`world` in this case--and select Delete Hierarchy to delete the rest of the model.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_05.png)

Run a clean-up to remove all the saved node names, materials, etc - otherwise Blender will rename all of Shizuna's nodes and materials.  (File menu -> Clean Up -> Recursive Unused Data-Blocks).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_06.png)

## Separating the glTF mesh and removing unneeded parts

Select her body mesh (now the only remaining object) and, in Edit Mode, separate the mesh by materials.  (Mesh menu -> Separate -> By Material, or press `P`)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_07.png)

Her body has 9 submeshes, of which we only want to keep 4 - mesh_body_c56, mesh_body_c56.001, mesh_body_c56.002, mesh_body_c56.003.  (Your numbers may be different, depending on the order Blender uses.)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_08.png)

Delete any parts of the meshes that you do not intend to transfer.  I will be getting rid of the hair ribbon, and keeping Shizuna's hair ribbon instead.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_09.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_10.png)

## Choosing a weight transfer method

For this mod, where the two skeletons are very similar because both Agnès and Shizuna are females in the same game, manual weight transfer will absolutely be the best method.  We will explore this method first, [below in the next section](#Preparing-for-manual-weight-transfer).

If you are transferring from a completely different rig (*e.g.* Ys to Kuro), another option is automatic weight transfer, which we will discuss [below](#automatic-weight-transfer-as-an-alternative-method).

## Preparing for manual weight transfer

Now we need to evaluate the weight groups, to make sure the donor model meshes are compatible with the recipient armature.  We will do this for each mesh.  *Weight groups are assignments that bind the vertices to nodes on the skeleton.  These assignments **must** be correct, or the GPU will not know where to put the vertex in 3D space.*

We will start with the swimsuit itself, mesh_body_c56.001.  We will be repeating all of these steps for every mesh we transfer.

*NOTE: Most of the images below are from an older version of this tutorial, so the mesh names may be different.  For example, mesh_body_c56.001 will appear as 2_mesh_body_c56_00.vb.*

Before scanning for missing groups, go ahead and delete any unneeded groups.  In object model, go to Object Data Properties in the sidebar (accessed via the upside down green triangle icon) on the side bar, vertex groups, and select Delete empty (unlocked) vertex groups (this is one of the plugins linked at the top of the page).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_11.png)

Now, we will look for any vertex groups utilized by Agnès' swimsuit that is not available in Shizuna's armature.  Go to the same menu and select Lock groups using VGMap (this is the other plugin linked at the top of the page).  Select one of the recipient vgmaps *for the body mesh* from the backup folder - *all the body vgmaps should be identical if you used the default settings of kuro_mdl_export_meshes.py.*  If not, you can select them all as I am doing here.  *Do not select the hair or shadow mesh maps!*
  
![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_12.png)

Looking through the list, almost every bone is available from Shizuna's armature, but LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, RightKosiHimo02, MuneRibon01 and MuneRibon02 are missing.  (These are physics bones, used for the swaying of the ribbons - they do not exist for Shizuna.)  We will have to remove those from the swimsuit model.

*NOTE:* [In the next tutorial](https://github.com/eArmada8/kuro_mdl_tool/wiki/Transferring-a-costume-with-new-physics-bones-and-adapted-animations), we will discuss how to transfer these bones and their physics instead of deleting them.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_13.png)

In order to remove the missing weight groups, we will have to transfer their assignments to bones that are present on Shizuna.  For the animation to proceed correctly, we will transfer these groups to the nearest common ancestor (which is usually the parent).  We need to examine the armatures of the donor (Agnès) and recipient (Shizuna).

Looking at Agnès' armature, you can see that the parent of LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, and RightKosiHimo02 is Hips, and the parent of MuneRibon01 and MuneRibon02 is Spine2.  Shizuna has both Hips and Spine2 (as does every model).  *Note: if you already deleted Agnès' armature, just import the model again temporarily.*

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_14.png)

This is our goal, moving the weight of LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, and RightKosiHimo02 to Hips, and moving the weight of MuneRibon01 and MuneRibon02 to Spine2.  Then we should be able to safely delete LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, RightKosiHimo02, MuneRibon01 and MuneRibon02.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_15.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_16.png)

Unlock all the weight groups.  In the sidebar, click Modifier Properties (the wrench icon), then Add Modifier, then Vertex Weight Mix.  Set A to the bone we keep (Hips), B to the bone we will delete (LeftKosiHimo01), set Vertex Set to VGroup A or B, set Mix Mode to Add.  Repeat for LeftKosiHimo02 (to Hips), RightKosiHimo01 (to Hips), RightKosiHimo02 (to Hips), MuneRibon01 (to Spine2) and MuneRibon02 (to Spine2).  Apply the modifiers (it is in the drop down menu next to the camera icon).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_17.png)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_18.png)

Check in weight paint mode to make sure that Hips and Spine2 have received the weight.  Now it is safe to delete the weight groups.  Delete LeftKosiHimo01, LeftKosiHimo02, RightKosiHimo01, RightKosiHimo02, MuneRibon01 and MuneRibon02.

Repeat for each mesh you are transferring.  So I did this 4 times in total, for mesh_body_c56, mesh_body_c56.001, mesh_body_c56.002, and mesh_body_c56.003.  (mesh_body_c56.002 and mesh_body_c56.003 did not require any weight group removal at all, and mesh_body_c56 required transfer of Tai01 to Spine2.)

*Optional:* To keep things simple, I will rejoin all the meshes back together into a single mesh.  Select them all, and join them (Object menu -> Join, or press Ctrl-J).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_19.png)

## Notes on donor materials

This is a good time to take note of the submeshes you are transferring, and the materials they use.  In the Object Materials sidebar tab, you can see that our model uses `body_skin`, `cloth_white`, `rim_pale` and `metal`.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_20.png)

We need to resolve any material conflicts.  Examine `chr5117/material_info.json` and make sure there are no materials that have the same name as our donor model materials.  You will notice `body_skin` is already present, but do not worry about this specific one since they are all the same except for skin color; we will use Shizuna's version.  But there are two conflicting `metal` materials, you will want to rename the donor material now.  Let's rename `metal` to `metal2`.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_21.png)

*NOTE:* Be sure to [delete Agnès' armature and perform a clean-up](#deleting-the-donor-armature) if you have not already done so.  It is *critical* that you delete the armature and perform the clean-up before importing Shizuna's model, or Shizuna's armature will have numerous nodes automatically renamed, ruining the armature!

## Weight Transfer

Now let's prepare Shizuna's model to receive the donor mesh from Agnès.  Go ahead and import Shizuna's model (chr5117.glb).  *BE SURE TO USE Bone Direction to Blender (best for re-importing)!*  Here I have hidden all of Shizuna's model except for her body.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_01.png)

Before moving on to weight transfer, we will scale the donor body, since Agnès is shorter than Shizuna.  Select her body and scale it upward.  Object menu -> Transform -> Scale, then pull the mesh until the two models line up.  

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_02.png)

*Tip: I will often use the hands and fingers as a reference to scale, which results in a fairly precise result.*

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_03.png)

Then apply your changes (Object menu -> Apply -> Scale).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_04.png)

*Note: Scaling is often an exercise in compromise.  I will do my best to make sure things like fingers, shoulders, etc line up as much as possible, to make the animations and scale look natural.*

Next, let's plan out what we are deleting and what we are keeping from Shizuna (the recipient).  For the body mesh (2_mesh_bodyRe02), we will delete her body including most of mesh_bodyRe02.007 (I want to keep the hair ribbon).  Go ahead and delete all the body meshes.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_05.png)

For the ribbon, do a partial delete in edit mode.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_06.png)

Join the remaining meshes back together.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_07.png)

Rename the mesh back to its original name `mesh_bodyRe02`.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_08.png)

Now we can join the new body to Shizuna's body (what remains of it).

In object mode, in the Outliner, select the donor mesh mesh_body_c56 (click) then select the recipient mesh mesh_bodyRe02 (ctrl-click).  Join the meshes (Object menu -> Join, or press Ctrl-J).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_09.png)

mesh_body_c56 is now gone from the Outliner, and all of its data has been transferred into mesh_bodyRe02.  ***Be absolutely sure you merged in the correct direction! A->B is NOT the same as B->A!***

## Exporting the model as glTF and extracting model data from glTF

This is an excellent time to check your work.  There is still a decent amount of tutorial left, but none of it matters if you cannot get your weights correct.  Therefore it would be prudent to load the model into game now to check your weights.

Do another recursive cleanup, and export your model as `chr5117.glb`, replacing the original.  Make sure that custom tangent vectors are imported, or the hair will be ruined.  (Data -> Mesh -> Tangents.)  *The screenshot below may be a bit confusing -> To make the Mesh menu appear, click Data first.*

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_10.png)

*OPTIONAL:* To reduce confusion between old and new files, remove everything in your `chr5117` folder except material_info.json.  (You may want to backup the .vgmap files elsewhere.)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_11.png)

Drag your newly exported chr5117.glb onto kuro_gltf_to_meshes.py, or preferably run `python kuro_gltf_to_meshes.py chr5117.glb`.  It will ask you to overwrite, this is normal since we did not actually delete the `chr5117` folder.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/03_12.png)

## Copying materials from the donor model (textures and shaders)

Be sure to read my detailed discussion on materials [here](https://github.com/eArmada8/kuro_mdl_tool/wiki/Modifying-materials-(textures-and-shaders)) to better understand these steps.

Now we need to edit the metadata and assign the materials.  Remember the file we saved, `material_info.json`?  We need to add the materials from Agnès' swimsuit.  Remember above we determined that we are adding meshes using `body_skin`, `cloth_white`, `rim_pale` and `metal`.  Again, we will just use Shizuna's `body_skin`. 

Open up Agnès's material_info (`chr5001_c56/material_info.json`), and copy out the sections `cloth_white`, `rim_pale`, and `metal`.  Paste them onto the end of Shizuna's material_info (`chr5117/material_info.json`).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/05_01.png)

*Note: Be very careful with commas!  I am using Notepad++, but if you are new to editing JSON, I HIGHLY recommend using a dedicated JSON editor like jsoneditoronline.org.  If you mess up even a single comma or bracket, python will reject your JSON and your build will fail!*

Remember to rename `metal` to `metal2` so that it matches the change we made in Blender!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/05_02.png)

I also [changed the shade](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#basic-texture-replacement) of the swimsuit a bit, making it silver.  You can download my modified texture here: [shizuna_c56_03_a.dds](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/shizuna_c56_03_a.dds).

Update `cloth_white` to use the new texture.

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

You do not need to delete the old materials (although you may, if you wish).  As of Kuro MDL Tools 1.5.2, the importer will pack in only the assigned materials and will ignore the rest.

[Repack your model and load it in-game](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#re-compiling-the-model).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/05_03.png)

We will still need to properly bond the neck to the head, but the weight transfer was successful!  *If your weight transfer is not successful, do not attempt to keep going.  Go back, fix your meshes, then return.*

## Connecting the recipient and donor meshes

Next, let's connect the body to the head.  Take mesh_bodyRe02 and again separate by materials in Edit Mode.

*NOTE: Again, most of the images below are from an older version of this tutorial, so the mesh names may be different.  mesh_bodyRe02.003 will appear as 2_mesh_bodyRe02_04.vb and mesh_bodyRe02.006 will appear as 2_mesh_bodyRe02_09.vb.*

I plan to keep the shape of Shizuna's head (mesh_bodyRe02.003) so I will only move vertices from the body (mesh_bodyRe02.006). Be sure to turn on [Snap To Vertex](https://docs.blender.org/manual/en/latest/editors/3dview/controls/snapping.html).  Move the vertices at the edge of mesh 9 to connect to mesh 4.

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

We will now duplicate the vertex weights from the donor head mesh (mesh_bodyRe02.003) to the recipient neck mesh (mesh_bodyRe02.006).  If the vertices at head and the neck have differing weights, then they will move separately when the model is animated (since the weights tell the GPU how much to move each vertex when the skeleton is posed).  Thus, the head and neck will come apart, which we definitely do not want.

There is more than one way to do this - this is the fastest way I have found.  I am going to make all the changes to the neck, since that is the donor.  I will not be changing the head.

We need the head to be temporarily part of the neck / body mesh.  Duplicate the head (Object Mode -> Object Menu -> Duplicate Objects, or Shift-D).  Hide the original head.

*OPTIONAL: The duplicate head is named `mesh_bodyRe02.009`, which will quickly become confusing.  I renamed it to `mesh_bodyRe02.duplicate_head`.*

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

*NOTE:*  In the screenshot above, I just selected all the faces of the head and deleted them, but you can also use Separate by Materials to quickly separate the two, and then just delete your duplicate head in Object Mode.

## Finishing up

[Pack and test your new model](#exporting-the-model-as-gltf-and-extracting-model-data-from-gltf).  If all went well, you have a new mod!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/06_01.png)

## Automatic weight transfer as an alternative method

The above tutorial is built around transferring one model to a very similar model from the same game.  But what if you want to transfer a model with a completely different skeleton?  An alternative method can be used when the vertex groups (weights) do not match at all.

First though, you will need to sculpt the donor body so that it matches the recipient body.  This is beyond the scope of this tutorial; there are many tutorials on Blender sculpting you can reference.  I will just transfer the same model (Agnès' DLC swimsuit to Shizuna).

*NOTE: This section of the tutorial expects you to be familiar with the process above.  Not every step will be shown, only steps that differ from above.*  For reference, this section replaces the [Preparing for manual weight transfer](#preparing-for-manual-weight-transfer) section.

For this method, we will not attempt to figure out which groups are missing and which are present.  Often when doing a mod like this, *none* of the groups match, making the exercise futile.  We will start by deleting *every group* from the donor mesh.  In Object Data Properties, under Vertex Groups, select Delete All Groups.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_01.png)

We will need a compatible mesh to transfer the weights from.  While we could use Shizuna's body, it has a lot of details that will affect our weights.  In this case, we will use her shadow mesh (`mesh_shadow`) instead.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_02.png)

We will want to remove her hair and jacket, leaving only her body.  Duplicate the shadow mesh; we will use the duplicate to do the transfer since we will be altering the mesh.  (Although you may want to remove the jacket in the final shadow!)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_03.png)

As stated above, the vertices of each face are separate, which is a pain.  Because we will not be using this mesh in-game, we can do merge by distance to fuse all the overlapping vertices together; this will make selection much simpler.  (In Edit Mode, Mesh menu -> Merge -> By Distance, or press `M`)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_04.png)

Select some of the jacket and hair (and the flaps of the jacket below).  Then use Select More repeatedly until you have selected all of the hair and jacket.  (Select Menu -> Select More/Less -> More or press `Ctrl Numpad +`)  You may need to use circle select to grab more non-contiguous faces and then repeat Select More again.)

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_05.png)

Delete her hair and jacket.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_06.png)

Now that we have removed the unneeded details, only the body shape will contribute vertex group weighting.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_07.png)

When we unhide the donor body, we can see the overlap is pretty good.  This is a good time to improve fit with sculpting if desired.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_08.png)

Select the donor body in Object Mode, and switch to Weight Paint Mode.  The donor body should have a color now (blue, assuming you have not yet assigned any weight).  The shadow body is still grey.  Click on the shadow body in the Outliner, so that now it is outlined in red.

Transfer weights (Weights menu -> Transfer Weights).

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_09.png)

By default, it transfers one group at a time, which is not what we want.  Change Source Layers Select to `By Name`.  For Vertex Mapping, you can play with the options, but for most transfers, you will want `Nearest Face Interpolated`.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_10.png)

We are not merging this mesh into the shadow; we are merging it into the body.  Therefore we need to get rid of any extra weight groups (and potentially do the steps above to get rid of weight groups by reassigning to the nearest common ancestor).  In Object Data Properties -> Vertex Groups, select Delete empty (unlocked) vertex groups.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_11.png)

Just as above, use Lock groups using VGMap and select Shizuna's body mesh vgmaps.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/02_12.png)

Scrolling up and down, we can see that there are no unlocked groups and weight transfer is done!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_12.png)

You can return to [Notes on donor materials](#notes-on-donor-materials) above and continue the tutorial.

After applying materials, joining the donor mesh to Shizuna's `mesh_bodyRe02` mesh, and exporting, I loaded the model into the game to find a working model!  This screenshot is taken before the final fusing of the head to the neck, but already I can see the animation looks quite good for an automatic transfer.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/transfer_tutorial_img/07_13.png)