# Modifying materials (textures and shaders)

This is a deep dive on materials and how to change shaders.  If you just want to change a texture, please refer to the [basic modding tutorial](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#basic-texture-replacement).  The second half of this tutorial on obtaining UV (texture coordinate) maps is [here](#uv-maps-and-partial-texture-transplant).  Thank you to Arc for much of this information!

## Understanding materials

Materials are the combination of textures and a pixel shader (a small program used by the GPU to draw the object).  The shader will apply the textures to the object, and then modify the appearance (e.g. applying shininess and transparency).  We can change textures but *shaders cannot be modified*.  We can exchange one shader for another, however.  For a deep discussion on why shaders cannot be directly modified, [please refer to this tutorial](https://github.com/Trails-Research-Group/Doc/wiki/How-to:-Import-custom-models-to-Cold-Steel-IV).

Every mesh in a model must have a material applied to it.  This assignment is made in the mesh_info.json file, which is a plain text file in JSON format.  If you edit this file in notepad, you will see its assigned material.  For example, in Agnès' default outfit (chr5001.mdl), her jacket (2_chr5001_body_setup36_04.vb) is assigned to "cloth_wight".

Contents of polySurface4962_07.material:
```
    {
        "name": "chr5001_body_setup36",
...
        "primitives": [
...
            {
                "id_referenceonly": 4,
                "material": "cloth_wight",
...
```

Looking in metadata.json, we can see the material "cloth_wight".  Note that build_collada.py will look in material_info.json for the actual material definition, as information in mesh_info.json is nothing more than an assignment.

```
    {
        "id_referenceonly": 6,
        "material_name": "cloth_wight",
        "shader_name": "chr_cloth",
        "str3": "chr_cloth",
        "textures": [
            {
                "texture_image_name": "chr5001_03",
                "texture_slot": 0,
                "wrapS": 1,
                "wrapT": 0
            },
            {
                "texture_image_name": "chr5001_03_q",
                "texture_slot": 7,
                "wrapS": 1,
                "wrapT": 0
            },
            {
                "texture_image_name": "chr5001_03_n",
                "texture_slot": 3,
                "wrapS": 1,
                "wrapT": 0
            },
            {
                "texture_image_name": "toon_cloth2",
                "texture_slot": 9,
                "wrapS": 2,
                "wrapT": 2
            }
        ],
        "shaders": [
            {
                "shader_name": "frozen",
                "type_int": 0,
                "data": 0
            },
...
        "material_switches": [
            {
                "material_switch_name": "SPECULARMODE",
                "int2": 1
            },
...
        "uv_map_indices": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "unknown1": [
            0,
            0
        ],
        "unknown2": [
            0,
            2,
            6,
            0.0,
            1
        ]
    },
```

There are 5 sections to each material:
1. The shader itself, described by name.  "shader_name" and "str3" which seem to be identical.  In the case above, "chr_cloth" refers to a compiled version of chr_cloth.fx, which is generally in a binary file (e.g. chr_cloth#a1b2c3d5.fxo.
2. The texture assignments.  Above you can see a base texture (chr5001_03.dds in texture slot 0), a normal map (chr5001_03_n.dds in texture slot 3), mask map (chr5001_03_q.dds in texture slot 7), and a gradient map (toon_cloth2.dds in texture_slot 9).
3. Tuneable shader parameters.  The parameters themselves can be tuned by changing the numbers; however the parameters themselves cannot be changed.   For example, if "highLightIntensity_g" is not present, you cannot add it.  You also cannot delete parameters that the shader expects to be present.  Finally, some shader switches are here, we do not know why - assume you cannot change any parameters that start with "Switch_".
4. Shader switches.  These tell the compiler how to configure the shader (what features are present or absent).  These cannnot be changed.
5. UV Map Indices - These tell the shader which UV map to assign to which shader.  There are always 8 numbers, even if there are fewer than 8 textures.
6. Unknown values - We do not know what these are for.

## Modifying the material without changing it

To change textures, see [the basic modding tutorial](https://github.com/eArmada8/kuro_mdl_tool/wiki/Basic-Modding-Tutorial#basic-texture-replacement).  Note that if you are not changing the material, then you can change the textures but NOT the texture slots.  (*e.g.* If the material expects a normal map, you *must* provide one.)  You cannot simply remove the slot and you cannot add new slots, unless you change the material.

*Note that Kuro expects the textures to be vertically flipped, even BC7 textures.  Also note that texture slot 7 is something called a mask map, which is 4 greyscale textures combined into a single texture - emissive texture on the red channel, detail on green, occlusive on blue and alpha on alpha.

To change the tuneable parameters, simply modify the numbers.  Send "glowIntensity_g" into the stratosphere if you like.  We do not know what the valid ranges are for each parameter.  Experiment, or look at other models / materials.  Again, you cannot add or remove parameters without changing the material, and to my knowledge you cannot change values for "Switch_" parameters.

To change the texture sampler definitions, you can edit the values.  Valid values for wrapS and wrapT 0 (REPEAT), 1 (MIRROR) and 2 (CLAMP).  [Here is a tutorial on what these values mean](https://webglfundamentals.org/webgl/lessons/webgl-3d-textures.html) - keep in mind the tutorial was written for WebGL, but the fundamentals are the same.

You cannot change the shaders or the shader switches without changing the material.  Changing the shaders themselves *is* changing the materials, see the next section on how to do this.  (Changing the .fx file without changing the parameter list [will lead to crashes](https://github.com/Trails-Research-Group/Doc/wiki/How-to:-Import-custom-models-to-Cold-Steel-IV#updating-shader-paths).)  Changing the shader switches will have no effect at all; those switches will be compiled into dummy .fx.phyre files that are discarded.

## Changing the material

Materials can be swapped out with other valid materials.  This is mainly if you need shader features that the current material does not provide.

For this tutorial, I am going to attempt to shorten Agnès' skirt (2_woman01_body79_05.vb of chr5001_c03.mdl) slightly, using texture transparency.  Here you can see I have removed the bottom of her skirt.

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/material_tutorial_img/01_01.png)

Notice however that the transparent part of the skirt is black, instead of transparent:

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/material_tutorial_img/01_02.png)

We can see why when we look at the material shader.  [Above](#understanding-materials), I had identified Agnès' skirt as "c03_wear_akarui_W" by peeking inside mesh_info.json.  Going into "material_switches" within "c03_wear_akarui_W" in metadata.json, I can see that "SWITCH_ALPHATEST" is not present.  Under "shaders" (the parameters), "Switch_AlphaTest" is set to 0.

We may or may not be able to just turn the switch on.  That is because turning on the switch changes the configuration of chr_cloth.fx, and we are unable to compile a new configuration.  We ***must*** use an existing shader configuration (one of the chr_cloth#________.fxo files that are already in the game).

The safest thing to do is to completely transplant in a new material from another model (because chr5001_c03.mdl does not have any configurations of chr_cloth.fx with SWITCH_ALPHATEST enabled).  I found one, "cloth_other" from chr5001_c55.mdl, that is very similarly configured.  It is possible to slowly transfer all the parameter values from "cloth_other" to "c03_wear_akarui_W".

However, after careful study, I can see that the real difference with SWITCH_ALPHATEST is that it allows us to change Switch_AlphaTest from 1 to 0.

So to the "material_switches" section of "c03_wear_akarui_W", I add:

```
            {
                "material_switch_name": "SWITCH_ALPHATEST",
                "int2": -1
            },
```

And in "shaders" I switch Switch_AlphaTest to 1.  (I also turn off double-sided, so the pleats are not showing through.)

```
            {
                "shader_name": "Switch_AlphaTest",
                "type_int": 0,
                "data": 1
            },
            {
                "shader_name": "Switch_Metal",
                "type_int": 0,
                "data": 0
            },
            {
                "shader_name": "Switch_DoubleSide",
                "type_int": 0,
                "data": 0
            },
```

This time, after I [compile the model](https://github.com/eArmada8/ed8pkg2gltf/wiki/Basic-Modding-Tutorial#re-compiling-the-model), the transparency is working!

![](https://github.com/eArmada8/kuro_mdl_tool/blob/master/doc/material_tutorial_img/01_03.png)