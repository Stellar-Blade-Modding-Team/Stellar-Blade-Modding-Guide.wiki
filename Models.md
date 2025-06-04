# Overview
Models from Stellar blade and other game's extracted mesh assets plays the main role of mesh modding. As one of the most popular section of modding category, you will need to understand the princple of model import and learn the basic of how to use blender and UE.
We will be scripting the basic guide of import any in game meshes back to the game.

If you completed this guide, you can nagaviate to [Custom Model Import Guide](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Custom-Model-Importing-Guide) for advanced rigging tutorial.

# Previewing and Exporting

Follow the [Extraction tips](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Extracting-game-files#extraction-tips) to find and preview your targeted mesh you planned to modify and export it from Fmodel. 

For previewing, simply double click on the uasset that's for the model inside the subfolder it located. A 3D Viewer window inside Fmodel will be opened and you can inspect the model.uasset details.

> *example CH_P_EVE_09.uasset

![Capture](https://github.com/user-attachments/assets/2d33aa7c-09d8-48a4-818f-391276195fca)

# Importing to Blender
-_Tips: keep in mind that psk format still works but we will be mainly using uemodel format as example for this guide._

## Required plugins
[Blender UEFormat Addon](https://github.com/h4lfheart/UEFormat/tree/blender)

[Blender PSK/PSA Addon 4.0+](https://github.com/DarklightGames/io_scene_psk_psa)

## Step 1: Import Setting
Launch Blender. Remove object, camera and light from the default scene.

Before we import the extracted uemodel file in blender, you need to have ueformat plugin installed and finish import settings down below.

If your blender scene doesn't show a drop-addon lists, click the "<" button which sits on the middle sideline in-between the object menu and main scene window.

> Find UEFormat tag in the dropped menu and click in > change the general scale from 0.01 to 1

> On the right side click in Scene> Units> change Unit scale from 1 to 0.01

![Capture23](https://github.com/user-attachments/assets/da14ccf7-4277-4230-a249-3835b6883e82)

## Step 2: Mesh Import
Once Import Setting is done you can start import your extracted asset into blender scene.

> File> Import> Unreal model (.uemodel)

![Capture5](https://github.com/user-attachments/assets/c71cc28d-91dc-47c7-bd04-f73f42d9e2d6)

Inside the new window the Generate Scale should have been 1 if you done everything correct in the previous step.

 Click Import model.

## Step 3: Mesh Export

Once model is imported in your blender scene, you will see the object carries the in game ID's on its name. Double click on it and rename from its previous name to Armature.

![CaptureaC](https://github.com/user-attachments/assets/42c5bfa0-7f0d-4a41-9c9e-cd70a09f9a92)

> *example CH_P_EVE_09_LOD0_Skeleton > Armature

You can make any edits on the imported model in blender. However for the purpose of verifying if your model is successfully imported in game, we suggess you to make some obvious changes on the mesh such as removing vertices on capes, gloves or any parts of the model, or use sculpt brush to make a drastic deform.

Once your finished mesh editing, It's time to export.

> File> Export> FBX (.fbx)

In export setting: 
Disable "add leaf bones" in Armature section and change other settings as the image shows.

![Capture](https://github.com/user-attachments/assets/cd1b05aa-8a1a-44c8-9c7d-5ed3eb4a40bb)
![Capture2](https://github.com/user-attachments/assets/b1108947-0265-4685-9124-d2e6e817e895)

If there's no other objects aside your game model in the blender scene, you can export it right away but make sure the name is identical as what the model.uasset uses.

> *example CH_P_EVE_09.fbx

 IF you have other objects exists in the scene you must delete those before processing this step.

-_Tips: Alternatively you can also do selective export._

_Select your object which include it's armature and actual model in the scene >_

>  Go in export setting > Include> limit> tog on selected objects

_This will ensure blender only export fbx file for the selected objects from the scene._

# Importing to UE

First make sure you created your Uproject and completed [Uproject Setting](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Uproject-Setting)

Once it's done, you need to start building folder structure inside your Uproject. Right click on Content folder and start creating new sub folders each by each. The structure has to follow what the game file uses for your imported asset to be loaded up in game.

> *example Art\Character\PC\CH_P_EVE_09

Make sure the name of each subfolder in Uproject is identical as the game file has.

![image](https://github.com/user-attachments/assets/b96316c9-eab5-41e6-9307-29075514cf25)

To import your model.fbx inside Uproject, you can simply drag and drop it to where it should be located or click manual import button to navigate to your exported fbx file. 

Keep the import setting window as what the image showed below:

![image22](https://github.com/user-attachments/assets/fb55ab50-8f39-496a-9b5c-3590844ea5f3)

In Stellar Blade, all costumes for Eve shared the same skeleton so it can be assigned with any of your imported asset.

If you are not doing any material instance related edits, move the imported material asset that came with into Materials folders. You can review what the material name is and where it should be placed in Fmodel by inspecting the output window when click on the material.uasset.

Inspect any possible spelling errors or naming mistakes before you continue. 

Click "Save All" once done.

## Known inverted bone with incorrect flipped weight issue solution:

![image222](https://github.com/user-attachments/assets/15865ca2-89fd-4360-80ee-ce7bbe22ca65)

For stellar blade eve's model, no matter you export the asset as uemodel or psk format, it comes with issue that might causes some part of the model deform by the corresponded bones when imported it back to game. Down below are the list of the issued bones:

> Ab-L-AX1

> Ab-L-AX2

> Ab-L-BrochiUp

> Ab-L-Venter

> Ab-R-AX1

> Ab-R-AX2

> Ab-R-BrochiUp

> Ab-R-Deltoid

> Ab-R-Venter

> Ab_09Gear_L0

> Dm-R-AX2

> Dm-R-Breast-Point

> Dm-R-Trape

There are two methods to solve this problem.

### Method 1 : Vertex weight mix transfer
Since the bone assigned with its vertex weights, the first solution is to bypass all the issued weights and rework it by mix it with other weights for the functional bones.

In other word, simplify the rigging and remove any problematic weight or mix it to another functional weight.

Transfer the problematic Weight A into a close Weight B that doesn't deform that much and that is also close to it, then clear Weight A entirely. The following weights can be mixed with no visible issues.

Ab-R-Breast > Ab-L-Breast

Ab-L-BrochiUp > Ab-L-UpperArm-Tw1

Ab-R-BrochiUp > Ab-R-UpperArm-Tw1

Ab-L-Deltoid > Ab-L-Trape1

Ab-R-Deltoid > Ab-R-Trape1

Use vertex weight mix modifier to combine the two vertex groups.

> click on the model in blender scene> find modifiers tag and click> add vertex weight mix modifier

![image11111](https://github.com/user-attachments/assets/74349c0b-bd37-4f18-8340-2d51ecf35072)

After combining you can remove the previous vertex group that was assigned to the issued bone.

The result would be both mesh parts with the combined vertex weight assigned will have their movement affected by the single functional bone. For example the right breast after combining would be controlled by Ab-L-Breast Bone in the game.

![image2211](https://github.com/user-attachments/assets/523ab649-275a-41a9-9c99-1396cf223764)


### Method 2: ABP fix





editing...

Next we will move on to the [Packaging Mods](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods)
