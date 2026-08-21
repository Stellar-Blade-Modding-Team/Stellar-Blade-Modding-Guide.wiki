# Overview
> [!IMPORTANT]
> This section was written by our member [peek6](https://github.com/peek6) and improved by [HeartBee](https://github.com/StellarBladeModding) & [Lady-420](https://github.com/Lady-420). In this document we will be introducing how to import MIs(Material Instance) and dummy MMs(Master Material) in Unreal Editor for Stellar Blade.

Appreciate Modder [peek6](https://github.com/peek6) for providing source document and tips.

If you are beginner of Unreal Editor and want to have a ground understanding of material usage in Unreal Engine games such as Stellar Blade, Follow this [page](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Creating-A-Material-Instance) for more details.

# Previewing and exporting

We will be mainly using [FModel](https://github.com/4sval/FModel) to extract MI JSONs.

# Workflow in UE

> [!NOTE]
> This workflow is based on having Json2DA plugin installed for your Uproject.

## Required Plugin

[Json2DA](https://github.com/peek6/Json2DA/tree/ff7rebirth_UE426)

## Step 1: Installing plugin

Move the (branch = ff7rebirth_ue426) into your Content/Python directory. Create a folder named `Python` if there isn't.

![Screenshot_1617](https://github.com/user-attachments/assets/c6f6406f-073c-4fa1-9fe7-1160368e1e81)

## Step 2: Uproject setting

> [!NOTE]
> First make sure you have finished the step of [Creating UE Project](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Creating-Uproject) for your mod.

In Unreal editor we need to enable the **Python script editor plugin** and **Editor scripting utilities plugin** for running Json2DA.

![Screenshot_1618](https://github.com/user-attachments/assets/56c94b1c-4918-4ed8-b676-d726d8719d4c)

## Step 3: Creating Dummy Materials & Material Instances

### OPTION 1 - Use for MIs which have static flags:

![image](https://github.com/user-attachments/assets/b167bc72-d783-4ba6-9e64-7c21805902d1)


https://github.com/user-attachments/assets/40e3d514-6af9-41ef-a8dc-e86a731c95e8


1) In UE, right-click inside a folder -> create a Material (NOT a Material Instance / MI), and name it with the same name as the original game's MI whose properties you want to inherit. Let's call it `MI_Source`, but its name and directory must exactly match the original game MI whose properties you want. 

2) Right-click on the `MI_Source` material, and select scripted actions -> Import MI JSON 2 MM -> select your MI JSON.

3) Right-click again on the `MI_Source` -> Create Material Instance. Keep the generated name if this instance, let's call it `MI_Target`, is not supposed to replace a different material. But if you want to change the material of Eve's costume then give it the name of the MI you want to replace.

4) Double-click on the `MI_Target` and in the "Global Texture Param" section, enable ONLY the assets you modified and save. You will also notice if you scroll down at the bottom that the parent is selected to be the `MI_Source`. You can safely close the menu now.

5) Double-click on the mesh and in the "Material Slots" section, choose the `MI_Target`. You could also simply drag and drop them into the slot.

> [!WARNING]
> Do not put `MI_Source` into the material slots of skeletal mesh. Do not enable texture slots for the textures you dont replace in the created Material Instance. Enable only texture slots for the texture you imported and assign it in the Material Instance setting.

6) Save all.

7) Only include `MI_Target` and your textures in your chunk/label by following the instructions of [Packaging Mods](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods). DO NOT INCLUDE THE DUMMY MATERIAL (i.e., `MI_Source`) in your chunk.


### OPTION 2 - It should work without modifying any meshes, but may have issues if the MI has static flags:

![image2](https://github.com/user-attachments/assets/bdda4e12-9d42-44e4-a1bf-428de2920fff)


1) Create the parent master material for your MI, and make an instance of it.  Name them as in the original game.

2) Right-click on the master material asset, select scripted actions->Import MI JSON 2 MM and select your MI JSON.

3) Right-click on the MI asset, select scripted actions->Import JSON 2 MI and again select your MI JSON.

You can now change the textures or other params of your MI and include the modded MI in your chunk by following instruction of [Packaging Mods](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods)

## Never include any dummy MMs in the chunk for your mod:

The dummy material hooks up all the parameters in the instance as nodes which feed into an adder, so that you can create instances of that material (e.g. MIs), which have those fields available for you to mod.  

> *example MA_CH_P_EVE_09 

![Screenshot_1619](https://github.com/user-attachments/assets/414a33da-b019-4655-a7f6-ccf9f189045a)

> [!NOTE]
> It's a dummy material created by Scripted Actions->Import MI JSON 2 MM and selecting  `MI_CH_P_EVE_09_Suit.json` .  

Since it's a dummy, If you include it in your mod's chunk, it will crash the game.  But now, you can create an instance from it (e.g., an MI) called `MI_CH_P_EVE_09_Suit` and now run scripted actions->Import JSON 2 MI> again selecting `MI_CH_P_EVE_09_Suit.json`, which will populate all those parameters with specific textures etc. You can now modify that MI and point it to your own custom textures and include the MI in your chunk.

You can also replace an MI with your own custom MI which points to a different parent (e.g., a different dummy MM) having different properties. For example, if you have an MI for an opaque material and you want to make it semi-sheer. You can find a sheer material and corresponding MI, create a dummy MM and MI from it, and use that sheer MI instead of the original opaque one, pointing it to whatever textures you want.

As long as you can find a different MI to instance off which has the properties you want to inherit, then the best approach is to create a material, give it the name of that MI (whose properties you want to inherit), create an instance of it, and name the instance the same as the MI you want to replace (e.g., the one the mesh already points to). Then only include the instance in the chunk .

## For stocking material (by [HeartBee](https://github.com/StellarBladeModding))

![Stocking_Material_Result](https://github.com/user-attachments/assets/9a1358e4-7aed-4912-b6a2-49c8d237ef2f)

Here's a video showing how to replace skin with stockings material in UE.


https://github.com/user-attachments/assets/1fa2b735-491f-468f-9297-83a8af00b1cc


In this example, we will use the stocking material `CH_P_EVE_46_TypeB_M01` of "Silver Kunoichi" costume to replace the skin material `MI_CH_P_EVE_61_BB` of "Midsummer Alice" costume.

> *example MI_CH_P_EVE_61_BB

![Skin_Material](https://github.com/user-attachments/assets/65e4c790-4ce4-46c9-8edd-2b1f275e43af)

> example CH_P_EVE_46_TypeB_M01

![Stocking_Material](https://github.com/user-attachments/assets/4d7ca07f-c77e-4c1d-a399-cb8b1b75d728)

1) In UE, import the model/mesh of the outfit you want to have the stokings on (follow [Models page](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models))

2) Create a folder in the PC folder for the outfit from which you want to use the stocking materials, in this case folder `CH_P_EVE_46` and follow the [OPTION 1 from Step 3](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Materials#step-3-creating-dummy-materials--material-instances). But remember, we will replace something here.

3) When the model/mesh was imported, some materials were imported as well, and one of them is the skin material of that model which we want to replace.

4) Open the `MI_Target`, which is our stocking material now, by double-click and in the "Global Texture Params" section activate the "MASK_Stocking" option and also take note of the texture's name of that option, which in our case is `CH_P_EVE_46_BB_StockingMask`.

5) The mesh of the outfit, the stocking material and the StockingMask texture (which you can find in the texture folder of the outfit the stockings came from, `CH_P_EVE_46` in our case) needs to be assigned to the label.



## For glow material (by Salt)

![Screenshot_2025-06-25_204454](https://github.com/user-attachments/assets/047599fc-315e-4af3-a127-26b480436371)


Here's an video to show how to use script action in UE to make glow MI.

https://github.com/user-attachments/assets/bedc5d1c-7e40-4e01-8f2b-2dd45c7ee40b

> Example* MI_CH_EVE_30_GlowEmissive

![FModel_UOgFcAJK5d](https://github.com/user-attachments/assets/37b12990-fb96-4071-9bc2-a95e4a2a7986)

Some glow MIs are using the default color from `MA_MachineGlow` so it is not written in the properties json. Which means the json script is not enough on its own in this case. Fmodel can reveal the names if you set it to all material layers, in this case the name of the glow parameter is `Eye Core HDR Tint`.

![image](https://github.com/user-attachments/assets/d7eb4c1e-c2c4-469a-ab6e-b0a17cafc18e)

This requires adding a new vector parameter with that name to the parent material, which you can then edit in your custom MI.

![image2](https://github.com/user-attachments/assets/bfe65f26-da64-4cec-ab09-a66b11f69b60)

Color values in unreal is greater than `1.0` for glow , so you can set higher number for more noticeable glow effect in visual.

![image3](https://github.com/user-attachments/assets/c1659b05-0cdf-49be-83c4-60df74b0c8b6)


## For multiple material (by [HeartBee](https://github.com/StellarBladeModding) & [Lady-420](https://github.com/Lady-420))

![image111](https://github.com/user-attachments/assets/beae6134-12da-4a95-934b-4ad80f24fbfa)



> [!NOTE]
> This video shows how to replace the material of an outfit with a unique material that has multiple effects. The process is similar when you are doing it on the same outfit for your mod.


https://github.com/user-attachments/assets/2abf452b-1950-44e5-90f0-778670f1d192

In Stellar Blade there are some special materials that could content multiple visual effects more than just one, we call it Multple Materials. A good example of this type of material is `MI_RavensuitVinyl`from Raven's suit.

Let's say you want to replace the material `MI_P_EVE_08_Layered` of Punk Top outfit by using the `MI_RavensuitVinyl`, which is a transparent material that also carries visual effect of glow. Here's what you need to do:

1) Make your own emissive map in photoshop for your suit if it doesn't exists. Black part is none emissive and white is emissive. Here we borrowed one of the layer from it's ORM map as emissive just to show you for guide. For In game result check image above.

![image111](https://github.com/user-attachments/assets/54323934-3b65-4d8a-9e76-eeabf85737bd)


2) Import and/or creating the required materials, skeletal mesh, skeleton and then put them in the correct folder in UE (according to the directory shown in Fmodel).

3) Create material instance of `MI_RavensuitVinyl` and move the instance to the same folder as `MI_P_EVE_08_Layered`, delete `MI_P_EVE_08_Layered` and rename the instance to `MI_P_EVE_08_Layered`. 

4) Open the skeletal mesh and assign the new `MI_P_EVE_08_Layered` to the mesh.

> [!NOTE]
> Alternatively you can keep the MI's name as customized with for example `_inst` in name and just assign it to your skeletal mesh.

5) Now you can make the following changes to the new `MI_P_EVE_08_Layered` by opening it and:

    - You can change the shape of the glow by enabling emissive map, normal map and ORM map -> put your modified maps of those in the texture folder -> drag those into their respective slots in the material. 
    - You can change the color of the glow by enabling `EmissiveColor` and changing it.
    - You can remove the glow by changing the color of EmissiveColor to black (all the values to 0). The alpha channel does nothing for glow, so it can be kept as is.
    - You can play around the various other parameters to see how it effects your mod.

If you done everything right, you can achieve a mix of transparancy and glowing visual effect for your mod which will be very beautiful in some scenario. You can also make the whole emissive map in white and adjust the emissive strength in UE to have the semi glow effect covered over whole part of the suit by using this multiple material. More style combination and possibility for artistical purpose.

# Known Bugs and Issues

## Armpit joint shadow bug & solution:

![image](https://github.com/user-attachments/assets/ed53e8e8-68c0-44f1-9c00-0bb3ee1beb41)

### Method 1: Enable Compute Skin Cache (found by 11001011)

First enable skinning cache in the project options.

> Edit> Project Setting> Engine(Rendering)> Optimizations> Enable `Support Compute Skin Cache`

![2](https://github.com/user-attachments/assets/aeb978e5-1fe1-4149-b3b4-08fdc3962b81)

Restart your UE to apply changed settings.

Enable Recalculate Tangents in the LOD0 in your material property.

> Double click on Skeleton mesh> Asset Details> LOD0> Enable `Recalculate Tangents`

![3](https://github.com/user-attachments/assets/bdbbb698-b6aa-4996-b17d-b151def7f601)

Enable `Recompute Normals`

![Capture](https://github.com/user-attachments/assets/d49d0505-18bb-4b4a-9647-ccda72077201)

Click `Save All`.

However for custom model, you need your model painted with black and green vertex color to avoid seams. The devs did this for skin and some tight clothes, only leaving the neck line black. Otherwise it will give your model an extra seam with skin cache setting.

![image](https://github.com/user-attachments/assets/00b00ecb-cfed-44aa-a11d-aaaa68b6c08e)
![image1](https://github.com/user-attachments/assets/ec85684a-d640-4618-b4dd-b598f7bebc80)


In UE, when you enable setting in LOD 0 , the default is green channel  "Recompute Tangent Green". In Fmodel you can see game devs use this setting.

![image2](https://github.com/user-attachments/assets/6c98dde3-e8e0-4a0f-a41b-c89255dca5cb)

Select your model in object mode> Enter vertex paint mode> It's easier to see if you set viewport lighting to flat.

![Capture](https://github.com/user-attachments/assets/f93ea552-9609-400a-a947-ffeaeb5317c6)

Use full 1.0 green with max brightness: Hex code `#00FF00`. Paint the whole body to green expect neck line part , leave it as black.

![2](https://github.com/user-attachments/assets/7f046627-57c5-4192-bdba-c938ee4b4460)






