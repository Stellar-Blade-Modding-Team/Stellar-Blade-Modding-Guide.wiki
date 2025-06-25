# Overview
> [!IMPORTANT]
> Models from Stellar blade and other game's extracted mesh assets plays the main role of mesh modding. As one of the most popular section of modding category, you will need to understand the princple of model import and learn the basic of how to use blender and UE.
We will be scripting the basic guide of import any in game meshes back to the game.

> [!TIP]
> If you completed this guide, you can nagaviate to [Custom Model Import Guide](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Custom-Model-Import-Guide) for advanced rigging tutorial.

# Previewing and Exporting

> [!NOTE]
> Follow the [Extraction tips](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Extracting-game-files#extraction-tips) to find and preview your targeted mesh you planned to modify and export it from Fmodel. 

For previewing, simply double click on the uasset that's for the model inside the subfolder it located. A 3D Viewport inside Fmodel will be opened and you can inspect the model.uasset details.

> *example CH_P_EVE_09.uasset

![Capture](https://github.com/user-attachments/assets/2d33aa7c-09d8-48a4-818f-391276195fca)

# Importing to Blender
> [!NOTE]
> Keep in mind that `.uemodel` format from Fmodel works with some known bugs without neck seam because it's correct bone position upon export. So we will be mainly using `.uemodel` format as example for this guide. However we still included instruction for `.psk` import.


## Required plugins

[Blender UEFormat Addon](https://github.com/h4lfheart/UEFormat/tree/blender) (Recommended for correct bone position with model import)

[Blender PSK/PSA Addon 4.0+](https://github.com/DarklightGames/io_scene_psk_psa) (Require fix with neck seam issue by incorrect bone position)

[Blender FBX Exporter Fixes (Stellar Blade)](https://github.com/ByLemi21/Blender_SB_FBX_Fixes) (Recommended for fixing inverted bone bug upon export)

PS: Thanks to both [Lemi21](https://github.com/ByLemi21) and [Njaecha](https://github.com/Njaecha) for merging the updated FBX Exporter.

> [!WARNING]
> Install the FBX Exporter manually by dragging `io_scene_fbx` folder from the zip into `blender-4.x.x-windows-x64\4.x\scripts\addons_core`. Make a back up of the default `io_scene_fbx` folder before you replace it.

![Capture222](https://github.com/user-attachments/assets/d783bb95-d206-491e-91a4-9288dd8585ba)




## Step 1: Import Setting
Launch Blender. Remove object, camera and light from the default scene.

Before we import the extracted `.uemodel`/`.psk` file in blender, you need to have  UEFormat and PSK plugin installed and finish import settings down below.

> [!TIP]
> (UEFormat) If your blender scene doesn't show a drop-addon lists, click the `<` button which sits on the bordline in-between the object menu and main scene window.

> (UEFormat) Find UEFormat tag in the dropped menu and click in > change the general scale from `0.01` to `1`

> (UEFormat) Tog off `Import Sockets` option in UEFormat tag

> On the right side click in Scene> Units> change Unit scale from `1` to `0.01`

![451267215-da14ccf7-4277-4230-a249-3835b6883e8222](https://github.com/user-attachments/assets/a7cba55c-e0b7-4e0f-85dd-273a71b7da4b)

## Step 2: Mesh Import
Once Import Setting is done you can start import your extracted asset into blender scene.

> (UEFormat) Click `Import Model` in UEFormat Tag 

> (PSK) Go File> Import> Unreal PSK (.psk/.pskx) 

![Capture](https://github.com/user-attachments/assets/85d9639b-d5fa-40e1-b5d5-2d39c5af8b88)

![Capture5](https://github.com/user-attachments/assets/5ecf4a33-e4ab-4201-883f-977ec4e1b543)

> (UEFormat) Inside the new window the `General Scale` should have been `1` if you done everything correct in the previous step.

> (PSK) Inside the new window the `Scale` should have been `1` by default.

Click `Import`/`Import Model`.

> [!TIP]
> You can save your preset so the setting will always be applied when you launch your blender file. 

Open new blender project:

> Set units to `0.01`

> Import > UEFormat > Set scale to `1.00` > Cancel import

> Files> Default> Save Startup File

![image](https://github.com/user-attachments/assets/c330b228-68a7-4599-8240-99bcf98610b4)


## Step 3: Mesh Export

Once model is imported in your blender scene, you will see the object carries the in game ID's in it's name. Double click on it and rename from its previous name to Armature. Remove `0.01` from model's name if it's there.

> *example CH_P_EVE_09_LOD0_Skeleton> Armature for Skeleton(UEFormat)

> *example CH_P_EVE_09_LOD0 for Model(UEFormat)

![Capture33](https://github.com/user-attachments/assets/221ca0c7-5cd8-4d18-a5de-3062bdc3f9f3)

> *example CH_P_EVE_09> Armature for Skeleton(PSK)

> *example CH_P_EVE_09.001> CH_P_EVE_09 for Model(PSK)

![Capture1112](https://github.com/user-attachments/assets/53c1e2f6-389a-4fc4-8505-7dba5d815702)





> [!TIP]
> You can make any edits on the imported model in blender. However for the purpose of verifying if your model is successfully imported in game, we suggest  you to make some obvious changes on the mesh such as removing vertices on capes, gloves or any parts of the model, or use sculpt brush to make a drastic deform on your model.

Once your finished mesh editing, It's time to export.

> File> Export> FBX (.fbx)

> [!WARNING]
> In export setting: 
Disable `Add leaf bones` in Armature section and change other settings as the image shows.

![Capture](https://github.com/user-attachments/assets/cd1b05aa-8a1a-44c8-9c7d-5ed3eb4a40bb)
![Capture2](https://github.com/user-attachments/assets/b1108947-0265-4685-9124-d2e6e817e895)

> [!WARNING]
> If you are exporting head mesh with blendshapes (morph targets), you need to disable `Apply modifiers`.

![image](https://github.com/user-attachments/assets/c01f8e62-5916-44e1-90d5-8129eacab334)


If there's no other objects aside your game model in the blender scene, you can export it right away but make sure the name is identical as what the model.uasset uses.

> *example CH_P_EVE_09.fbx

IF you have other objects exists in the scene you must delete those before processing this step.


### Selective Export:
Alternatively you can also do selective export in blender.

Select your armature and actual model in the scene >

>  Go in export setting > Include> limit> Tog on selected objects> Click "Export FBX"

![Capture555](https://github.com/user-attachments/assets/919b3703-857b-4d90-8ed5-03031f68fe53)

This will ensure blender only export fbx file for the selected objects from the scene.

### Inverted Bone Fix Export:

> [!NOTE]
> Use Blender FBX Exporter Fixes and tog on `Inverted Bone Fix` option to export fbx for Stellar Blade. This exporter will fix inverted bone bug upon export. Tog off the option if you want the setting back to default exporter. 

![Capture2](https://github.com/user-attachments/assets/e58e399d-de2e-4417-aaae-c48f4c090f19)



# Importing to UE

> [!NOTE]
> First make sure you completed the step of [Creating Uproject](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Creating-Uproject)

Once it's done, you need to start building folder structure inside your Uproject. Right click on `Content` folder and start creating new sub folders each by each. The structure has to follow what the game file uses for your imported asset to be loaded up in game.

> *example Art\Character\PC\CH_P_EVE_09

Make sure the name of each subfolder in Uproject is identical as the game file has.

![image](https://github.com/user-attachments/assets/b96316c9-eab5-41e6-9307-29075514cf25)

To import your model.fbx inside Uproject, you can simply drag and drop it to the correct filepath or click manual import button to navigate to your exported fbx file. 

Keep the import setting window as what the image showed below:

![Capture4](https://github.com/user-attachments/assets/1b151300-6418-4972-a909-17951f21ebb8)


> [!NOTE]
> Keep in mind that if its your first time import fbx file in UE, there won't be any existed `Skeleton` in the option to assign because you first need a mesh in unreal for the skeleton to be generated. You can continue without skeleton in option menu for the first time.

> [!WARNING]
> For head mesh import from Stellar Blade you need to have `Import morph Targets` option togged on or the shapekeys on head mesh will be missing during import in UE (static facial animation in game).

![Capture666](https://github.com/user-attachments/assets/ed1e1cef-cf4a-4c8b-9edd-63b8ebff1b95)




> Click "Import All"

There should be your model (skeleton mesh), a skeleton asset and materials which been generated in UE. There will also be a physicsasset.

> [!TIP]
> If your cant find your imported model on the floor as the first sight of preview in UE, follow this [solution](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#floating-model-in-unreal-editor-preview--solution) to fix it. 

## Asset Inspection

### Inspect Skeleton info

In Stellar Blade, all costumes for Eve shared the same skeleton so it can be assigned with any of your imported asset in UE. You can inspect the skeleton details and the correct filepath for it with Fmodel . Rename your Skeleton to the correct one in UE if names are miss-matched. Move it to the right filepath.

![Capture](https://github.com/user-attachments/assets/8c74400f-7030-43a3-8158-286682a689d9)

>  *Example for CH_P_EVE_09

Click on the model.uasset and click on `objectpath` under `"ObjectName": "SkeletalMesh'CH_P_EVE_09'"`.

![Capture2](https://github.com/user-attachments/assets/12bda5df-c0d8-40d1-af55-3abfc976d680)

In new opened page find  `"ObjectName": "Skeleton'CH_P_EVE_01_Skeleton'"`

You will see `"ObjectPath": "/Game/Art/Character/PC/CH_P_EVE_01/CH_P_EVE_01_Skeleton.101"`. 

![Capture3](https://github.com/user-attachments/assets/aba0f743-a119-4dea-aa5a-d04366a1c1a7)

This contents skeleton name and filepath information. Rename your skeleton in UE to what been said there and move it to it's correct folder.

### Inspect PhysicsAsset info

![Capture](https://github.com/user-attachments/assets/2437efa8-c3cc-4f31-9196-b2c0f35abf66)

Click on the model.uasset in Fmodel and you should be able to find PhysicsAssset in the output window. You can also do `Ctrl+F` and search `Physic` to navigate to the related info. Rename and move it to the correct folder in UE according to Fmodel.

> Ctrl+F >Type Physic and search

![Capture23](https://github.com/user-attachments/assets/0f69ad93-a980-4c0f-94ba-50a93a4ff8db)

> [!WARNING]
> If you are not planning to assign PhysicsAsset in PrimaryAssetLabel then don't rename it and leave it as named as `CH_P_EVE_09_Physics`, otherwise your model will be invisible in game.

### Inspect Animation Blueprints info

Click on the model.uasset in Fmodel:

> Ctrl+F >Type anim and search

![Capture2](https://github.com/user-attachments/assets/903e3adf-fa7b-4de8-a2a6-2f85118bb499)

> Right click on your Skeleton Mesh in UE> Create> Anim Blueprint


![Capture2](https://github.com/user-attachments/assets/78b52523-08ee-4a62-a1df-d6f75e64ba2f)

Rename the created dummy AnimBP following by inspecting in fmodel.

> *example CH_P_EVE_01_Skeleton_AnimBlueprint> CH_P_EVE_09_AnimBP

![Capture](https://github.com/user-attachments/assets/e5110a3b-6c64-41a8-81a4-bdf5f9b2d3a2)

Assign the created AnimBP with your Skeleton Mesh.

> Double click on Skeleton Mesh> Find Skeleton Mesh In Asset Details> Post Process Animation BluePrint> Select your created ABP> Save All

![Capture3](https://github.com/user-attachments/assets/a9120a0a-8c2d-4e3a-a16b-59f892755631)

Move it to Blueprints folder.



> [!WARNING]
> If you assign dummy AnimBP you basically can't add your own post process physics, for example making physics with spring controllers. However for reimport original model from the game, you need to create a dummy AnimBP for your Skeleton Mesh and assign with it. Otherwise your mesh will have missing bone physics in game. But this wont bring back physic from the model that's using chaoscloth. Make sure to follow the name and filepath for your dummy AnimBP if you just want to reimport original models.  Make your own choice what's good for your mods and decide if you want to assign it or not.


### Inspect Materials info

Material name in UE should match with what you see in Fmodel. Rename your materials that came with to the correct one in UE if names are miss-matched. Move it to the right filepath.

![Capture2](https://github.com/user-attachments/assets/35420758-b6a9-40bf-b0ef-8984d3dedd5f)

The best way is still inspecting from model.uasset so you wont miss any materials that might store in other ID's filepath.

> Ctrl+F >Type MI_ and search

![Capture](https://github.com/user-attachments/assets/0d76fdf9-9eb7-4d7f-818e-2d9ef643c40d)

You can also review the material name and it's filepath with Fmodel by inspecting the output window after you navigated to "Materials" folder in Fmodel. But some model might not have all the materials stored in the same filepath. So keep in mind this might not be the best way to find filepath if some materials are located in other ID's folder.

>  *Example for CH_P_EVE_09

![Capture](https://github.com/user-attachments/assets/44aa1359-918a-4503-8941-50b4e5891a4c)

Alternatively you can also find the correct material name in blender when you inspect material proprieties on the model.

![Capture2](https://github.com/user-attachments/assets/415acac9-a530-494b-a27b-45a6b0fb3865)


Example for inspecting material instance : 

Click on the Material.uasset in Fmodel.

Find `"ObjectName": "Material'MA_CH_P_EVE_09'"` 

You will see `"ObjectPath": "/Game/Art/Character/PC/CH_P_EVE_09/Materials/MA_CH_P_EVE_09.0"`. 

![Capture5](https://github.com/user-attachments/assets/01fde17f-3a96-4430-be4d-6dd37a6cd887)

> [!WARNING]
> Inspect any possible spelling errors on names or filepath mistakes for everything in UE before you continue. 

Click `Save All` once done.

> [!NOTE]
> Next we will move on to the [Packaging Mods](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods)

# Known Bugs and Issues

## Inverted bone with incorrect flipped weight & solution:

![image222](https://github.com/user-attachments/assets/15865ca2-89fd-4360-80ee-ce7bbe22ca65)


For stellar blade eve's body models, no matter you export the asset as in `.uemodel` or `.psk` format, it comes with issue that causes some part of the model deformed by the corresponded bones when imported it back to game. 

> [!NOTE]
> You can now download the FBX Exporter to fix inverted bone bugs. follow the instruction from [here](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#required-plugins) to install the plugin and tog on `Inverted Bones Fix` in export setting. Export your model. 






### Legacy Method 1: Animation Blueprints fix (found by [koenji](https://github.com/koenjicode))

> [!TIP]
> This method only works for fixing model deformation during gameplay and pause menu. It doesn't prevent model to get inverted bones in Photo Mode. For the new definitive solution that fix both Inverted Bone Bug and Photo Mode Bug use the [FBX Exporter](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#required-plugins) .

> [!NOTE]
> Animation Blueprints are specialized Blueprints that control the animation of a Skeletal Mesh during simulation or gameplay, we can run this in Blueprints or in Skeletal Meshes as a Post Process Animation Blueprint.

In Stellar Blade, `Post Process Animation Blueprint` are used in Skeletal Meshes primarily for simulating cloth like physics with a plugin called Kawaii Physics.
If we're making a custom outfit, we don't really need the animation blueprint that is running in the original outfit (unless we're rigging directly to those bones that are being simulated by Kawaii Physics). Additionally we can still use things like NVCloth for creating actual cloth physics anyway.

This is where we can use our own Animation Blueprint in the process to correct some errors that are currently happening with the Stellar Blade Pipeline.


### Step 1: Create Animation Blueprint

Creating a Custom Post Process Animation Blueprint to Flip our Bones.

1. Right Click your Model(Skeleton Mesh) and create a new Animation Blueprint, alternatively you can Right Click in your Content Browser, then go to Animation > Animation Blueprint and then select the SB Skeleton.

Rename the created ABP to what the game has for your model. Assign it to the Skeleton Mesh.

### Step 2: AnimBP Workflow

![Capture](https://github.com/user-attachments/assets/4fc90eea-b31a-448b-97f1-25dabea13e05)

1. Double Click AnimBP. Right Click in any empty space on your newly created Animation Blueprint and type `Input Pose`. An Input Pose is required otherwise your animations will not work.

2. Drag off of your Input Pose and type `Local To Component`.

3. Type in `Transform` and select `Transform (Modify) Bone`.

4. In the Details Panel on the right update `Scale Mode` to `Add To Existing`.

5. In the Transform (Modify) Bone node itself, update the Scale to be `-1.0`, `-1.0`, `-1.0`.

6. In the details panel for the Bone To Modify add the first bone that is present on this list:

`Ab-L-AX1`

`Ab-L-AX2`

`Ab-L-BrochiUp`

`Ab-L-Venter`

`Ab-R-AX1`

`Ab-R-AX2`

`Ab-R-BrochiUp`

`Ab-R-Deltoid`

`Ab-R-Venter`

`Ab_09Gear_L0`

`Dm-R-AX2`

`Dm-R-Breast-Point`

`Dm-R-Trape`

> [!NOTE]
> Skip Ab-L-AX1 and Ab-L-AX2 if you are replacing Nier DLC Suits.

7. Make a copy of the Transform (Modify) Bone node and change the Bone To Modify for the other remaining bones in the list.

![Capture3](https://github.com/user-attachments/assets/0b94dedf-2e32-499e-8efe-79b0c32a8cff)

Click `Save` in AnimBP setting.

Click `Save all` in UE.

If done correctly your bones should be inverted back in-game.

### Step 3: Fixing The Bones For the Pause Menu 

In the Pause Menu some bones may be flipped around, most notably `Dm-R-Breast-Point`. 
A method of correcting this effect when the game is now paused has been figured out.

![Capture](https://github.com/user-attachments/assets/e8e84830-e40c-4728-bb1b-8af275e5f4a3)

1. Open up the `EventGraph` in your Animation Blueprint and find `Event Blueprint Update Animation`, if you cannot find it you can create it by typing for it by right clicking the empty graph and searching for it.

2. Right Click the empty graph and type `Is Game Paused`, create the node.

3. Right Click the red side of the newly created node and create a new `Boolean variable`, name it whatever, I went with `bIsGamePaused`.

4. Now head to your `AnimGraph` and find a Translation (Modify) Bone node that affects `Dm-R-Breast-Point` or any other problematic bones that get inverted when you pause.

![Capture4](https://github.com/user-attachments/assets/10e624b0-0f26-47cf-9d77-e7527bee88a9)

5. Right Click where there's empty space and type in the name of your created Boolean variable, you want to get a reference for it.

6. Drag off of your Boolean variable and create a select node (can use either `Select Float`, or the `Select node`).

> [!NOTE]
> The goal is to make it toggle between `0` or `1` (No Flip or Flip) depending on if the game is paused.
If your Select Node says Index set `False` to be `1.0` and keep `True` to be `0.0`.
However, if your Select Node says Pick A keep A to be `0.0` and set B to be `1.0`.

Click `Save` in AnimBP setting.

Click `Save all` in UE.

If done correctly, the problematic bones that fix themselves in the character select screen will not be flipped when the game is not paused, and be flipped when the game is paused.

### Video Guide Version by [koenji](https://github.com/koenjicode)

> [!NOTE]
> The Select Node being used is the Wild Card Select Node which is just called `Select` (not Select Float)

> [!TIP]
> The list of the Transform Modify Bone List would be the same as above.


https://github.com/user-attachments/assets/2f495fa2-eef5-4db7-9b25-048c87c5527d

### Install fixed AnimBP for your project:

> [!NOTE]
> If you don't want to create fixed AnimBP yourself, you can download the fixed AnimBP.uasset from [here](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/blob/main/CH_P_EVE_InvertFix_AnimBP.uasset).

> Extra the AnimBP.uasset file from downloaded.zip> 

> Move it to Unreal Projects/YourProjectname/Content/Art/Character/PC/CH_P_EVE_09/

![NVIDIA_Overlay_Ygxk8B2Uy7](https://github.com/user-attachments/assets/eb8a1990-6f35-468d-9e86-80143a6dcff7)

> Launch your Uproject> Right click on any asset> Click "Show in Explorer"

![image22](https://github.com/user-attachments/assets/51cc587b-019f-4aef-b0dd-0ba178e5e949)

> Find the AnimBP in UE and move it to Blueprints folder, or put it aside of Skeleton Mesh>

> Rename the AnimBP in UE to what it supposes to be called which reference for your Skeleton Mesh

![NVIDIA_Overlay_YKwbMpwjlm](https://github.com/user-attachments/assets/07e045c2-b201-45c4-b45a-a8c673a51175)

> Double Click on Skeleton Mesh> Find Skeleton Mesh In Asset Details> Post Process Animation BluePrint> Select your renamed AnimBP

> [!NOTE]
> Follow this [page](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods#step-1-primaryassetlabel) to create PrimaryAssetLabel and add the AnimBP in the list.

Click `Save all` and Package project.


## Ragdoll bug with PhysicsAsset & solution: 


https://github.com/user-attachments/assets/97f09897-33d8-4972-89fe-f5ee02ef832b


> [!NOTE]
> If you have PhysicsAssset renamed correctly according to Fmodel and added it in your PrimaryAssetLabel from step of [packaging mods](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods), It might leads to ragdoll bug and being invisible most of time after model sunk underground in game.

### Method 1: Kinematic Physic (found by [Code Breaker Umbra](https://github.com/xCode-Breakerx))

The bug has been confirmed as to be tied with `Physic Type` setting in PhysicsAsset. What you need to do to fix this bug is to go in your Uproject and find your PhysicsAsset:

> Click and open PhysicsAsset> Select all of the constraints (green circles on top left)> Find "Physic" tab on the right> Set the physics type to "kinematic"

![image](https://github.com/user-attachments/assets/b0f9600f-11d6-471f-9bc1-09e91da33447)

Click `Save` in PhysicsAsset setting.

Click `Save all` in UE.

This will prevent it from ragdoll after you assigned PhysicsAsset in PrimaryAssetLabel. Make sure its assigned in your Skeleton Mesh as well.


## Missing physics after import & solution:

Original unmodded model before import in game :

https://github.com/user-attachments/assets/d730d351-ec56-42f1-a89b-afc71f8c8be1

Imported model with missing physics on cloth in game:

https://github.com/user-attachments/assets/f34b9a65-9551-40ed-a9b5-9c05413fb551

> [!NOTE]
> The model might missing some part of physics after importing to game since some part of the model are using chaoscloth for physics. This has nothing to do with either assigning AnimBP or PhysicsAsset. 

The part of the missing physics might already have been rigged. However, being rigged doesn't mean that game devs can't use chaoscloth with it.

![image2](https://github.com/user-attachments/assets/f09777b5-7295-495b-ae4b-d4d6c0bbc0dd)

### Method 1: Activate Cloth Paint

To bring the physic back from missing, you'll have to weight-paint that part of the mesh with this UE inbuild `Acitive Cloth Paint` feature. 

![image3](https://github.com/user-attachments/assets/8f9875ed-2c5f-4b5e-b4f7-6b208b581fe9)

By weight painting on the part that has physics missing, it means the new physics you made wont have the same result as what the original physic game has on your mesh.

### Method 2: Assign dummy Animation Blueprints(found by Swood Aneue/kesshin7/[Minervha](https://github.com/Minervha))

The simple fix for missing cloth physic is by creating a dummy AnimBP and assign it to your skeleton mesh in UE. Do not assign chunk or add the dummy AnimBP in PrimaryAssetLabel. However, this method  works only for bone based physics. For suits like Crimson Wings that use Chaoscloth which is a different physics implementation, you will have to create chaos cloth physics manually.

https://github.com/user-attachments/assets/4a4b4852-3e2e-4464-89be-3fbce5ac8276

> Import .uemodel with "Import Sockets" disabled

> Export .fbx using Njaecha and ByLemi21's FBX importer (Invert Bones Fix enabled)

> Import .fbx to UE

> Right-click model and create new Animation Blueprint
> 
> Rename and move AnimBP accordingly (check for vanilla path and name in FModel)

> Assign dummy AnimBP to model, do not assign it to PrimaryAssetLabel

> [!WARNING]
If you assign dummy AnimBP to your Skeleton Mesh, you basically can't add your own post process physics so make your own choice what's good for your mods.

Package your project by following this [page](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods)




## Photomode bug with model explosion & solution: 

During mode reimport from blender, game asset will lose its negative scale value for bones and causing the game lose it's direction with wrong valued bones during animation which leads to what you see in the scene below.

https://github.com/user-attachments/assets/328b2768-aa62-44ca-8a64-ca600fc5776d

> [!NOTE]
> You can now download the FBX Exporter to fix inverted bone bugs in Photo Mode. follow the instruction from [here](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#required-plugins) to install the plugin and tog on `Inverted Bones Fix` in export setting. Export your model. 

If you are using UEFormat plugin, make sure you togged off `Import Sockets` option before importing your model as `.uemodel` in blender. 

If you are using PSK then select `Don't Export Bone Sockets` in Model Setting for Fmodel.




### Legacy Method 1 : Vertex weight mix transfer (found by Insider)

> [!TIP]
> This method also fixed the known [Inverted Bone Bug](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#inverted-bone-with-incorrect-flipped-weight--solution). But its modifying the vertex weights which isn't perfect. For the new definitive solution that fix both Inverted Bone Bug and Photo Mode Bug use the [FBX Exporter](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#required-plugins) .

Since the bone assigned with its vertex weight group, this solution is to bypass all the issued weights and rework it by mix it with other weights for the functional bones. 

In other word, simplify the rigging and remove any problematic weight or mix it to another functional weight.

Transfer the problematic Weight A into a close Weight B that doesn't deform that much and that is also close to it, then clear Weight A entirely. The following weights can be mixed with no visible issues.

`Ab-R-Breast` > `Ab-L-Breast`

`Ab-L-BrochiUp` > `Ab-L-UpperArm-Tw1`

`Ab-R-BrochiUp` > `Ab-R-UpperArm-Tw1`

`Ab-L-Deltoid` > `Ab-L-Trape1`

`Ab-R-Deltoid` > `Ab-R-Trape1`

Use vertex weight mix modifier to combine the two vertex groups.

> click on the model in blender scene> find modifiers tag and click> add vertex weight mix modifier

![image11111](https://github.com/user-attachments/assets/74349c0b-bd37-4f18-8340-2d51ecf35072)

After combining you can remove the previous vertex group that was assigned to the issued bone.

The result would be both mesh parts with the combined vertex weight assigned will have their movement affected by the single functional bone. For example the right breast after combining would be controlled by `Ab-L-Breast` Bone in the game.

![image2211](https://github.com/user-attachments/assets/523ab649-275a-41a9-9c99-1396cf223764)


### Mix Vertex Weight Transfer Script (by [Lemi21](https://github.com/ByLemi21))

> [!NOTE]
> This blender script is an improved version that's based on the mix weight transfer solution for the Inverted bone bug and Photo mode bug. The script deleted the `Ab-L-Deltoid` and `Ab-R-Deltoid` vertex weights instead of mixing it. The rest would be the same as before.

![image21](https://github.com/user-attachments/assets/a2227025-89c7-4256-b645-ef80368c2540)

You can check the difference from the image below. The deformation on shoulder looks better. 

![6F191204-8236-4B84-935E-09685B1E0AF42](https://github.com/user-attachments/assets/c645179a-3d63-4a21-9792-2301206fbe9f)

Download the Script from [here](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/blob/main/Mix_Vertex_Weight_Transfer_Script.txt) and copy the text from it :

> Open blender text editor

> Paste the script

> Select your mesh object 

> Hit the play button and Done

https://github.com/user-attachments/assets/72e9b5c5-5013-4b89-9908-2b255ece74ba

To be sure if the script worked, just check the  `Ab-L-Breast` vertex group and it should be like the image showed below:

![E183BA17-AB8D-4FAF-927F-81E6A3A38CF1](https://github.com/user-attachments/assets/6ec98587-1147-4ed9-9aaa-41b52369b7b7)







## Floating model in Unreal Editor preview & solution: 

![Desktop_Screenshot_2025 06 11_-_00 17 11 5822](https://github.com/user-attachments/assets/1db3aa8f-2d75-416a-8543-9979aebf7219)



Once imported your fbx in UE, you will see the scene being empty from the first sight during the model is being positioned to the sky above as image showed.

The reason here is because one bone from model was way below the floor in the psk/uemodel exports from Fmodel. It will take your view of the model in UE from how it looks high up in the sky to. Model wasn't actually floating, root was still at 0,0,0. It was just the floor moved down to the bottom socket bone.

![image](https://github.com/user-attachments/assets/fb43993a-31f0-4b4c-8cb8-39d8b888ece9)

https://github.com/user-attachments/assets/f10a0ba0-bf65-4f25-b331-3456e7232c3c

> [!NOTE]
> This only happens when you imported your model with socket bones. If you imported a model without socket bones it will appear normal on the floor in UE. 

If you are using UEFormat plugin, make sure you togged off `Import Sockets` option before importing your model as `.uemodel` in blender. 

If you are using PSK then select `Don't Export Bone Sockets` in Model Setting for Fmodel.



### Legacy Method 1: Remove FX_GunFire_Rail_End bone (found by [Ridog](https://github.com/Ridog8) and Salt)

Delete the bone in blender before exporting to fbx . The model will be positioned on the ground once imported in UE.

> Object Mode> Select Armature> Select FX_GunFire_Rail_End bone> Edit Mode> Press X and Delete

https://github.com/user-attachments/assets/60cc1f1c-dc88-4841-b26b-e1e1b93e9f9d

Now the model in UE preview should be placed on the floor as in the right position.

![Desktop_Screenshot_2025 06 11_-_00 18 14 502](https://github.com/user-attachments/assets/2cf7a1ad-2644-4aad-a2e6-ac804c7d9ad2)

### Legacy Method 2: Turn off Auto align floor to Mesh (found by Salt)


Turn of the setting showed above will disable UE align floor to the bottom bone of model.

To disable the automatic floor alignment to mesh in Unreal Engine, navigate to the Viewport's View Options dropdown and uncheck the `Auto Align Floor To Mesh` option. This feature, when enabled, causes the preview scene to dynamically adjust the floor based on the mesh's lower bounds. 

Here's how to turn it off: 

> Open the Level Viewport: Go to the viewport where your 3D scene is displayed.

> Locate View Options: Find the "View Options" dropdown menu, usually located in the top left corner of the viewport.

> Disable Auto Align: Within the View Options, locate and uncheck the "Auto Align Floor To Mesh" option.

https://github.com/user-attachments/assets/499d8343-3f73-4e4e-8d3c-fb20d92d47a4

By turning this off, your mesh will no longer automatically adjust its position relative to the floor based on its bounds. You can also adjust the position of the mesh along the Z-axis manually if needed after disabling the auto-alignment. 

## Umodel PSK model neck seam bug & solution (found by [Lemi21](https://github.com/ByLemi21))

After having issues with seams in the neck area between the Head and Body model, it's been found out that the Armature that is generated by the PSK Importer, is not quite accurate to the game one, while the one from UEFormat(`.uemodel`) Importer seems do a better job, we are not certain why the PSK Importer armature is not aligned, but here's a tricky hack  to fix this manually.

First of all make sure you extracted both `.psk` from Umodel and `.uemodel` from Fmodel. Follow this [page](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Extracting-game-files) for extraction.

![1](https://github.com/user-attachments/assets/d4617e37-6ae4-4e59-a9d6-0a5241eec169)

What we going to do is very simple, we import both skeletons using UEFormat and PSK Import, After importing, make sure they're both same scale, then we going to use a custom script, to copy and transfer the position of the bones from the `.ueodel` to the `.psk` armature/skeleton bone positions.

### Step 1: Import setting

Before you import any asset in the blender scene make sure `scene unit scale` set to `0.01 `

PSK Importer with scale of `1`

UEFormat scale with scale of `1`

![4](https://github.com/user-attachments/assets/f1fc3428-de5c-465a-90fd-6e3a7d87d60e)

### Step 2: Align two Skeletons and run Skeleton Position Transfer Script

With both Skeletons/Armature aligned by correct import setting, we going to use the script to copy the position from Skeleton A to B.

Object Mode:

> First select .uemodel Skeleton 

> Hold Ctrl and select .psk Skeleton

> Open new Text Editor and past script in there then click Run button

![3](https://github.com/user-attachments/assets/22ffa47f-7ab5-4487-81db-11670b2a4c56)

Video version down below: 

https://github.com/user-attachments/assets/8064e4c0-81d1-48f9-b82c-b8cc9e22ffbb

Download the script from [here](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/blob/main/Skeleton_Position_Transfer_Script.txt).

For reference, here's the same bone from both armature, very small difference in their locations, but enough to have visible seams in-game.

![Capture22](https://github.com/user-attachments/assets/4662a5ad-57cd-4c2a-a9a7-b7c2b4aa82ff)

Once done you can remove `.uemodel` armature.


## Seams on model when import in UE & solution: 

![image2](https://github.com/user-attachments/assets/e12cbcec-625b-4c6b-a69e-14a132247f63)


### Method 1: Enable Import Normals (by Salt)

When you import a uemodel/psk into blender, the mesh has it's vertices ripped along all UV seams (this is normal for game engines). It looks seamless in Blender because the mesh normals hide the seams. You can either merge all vertices in blender, or just import the normals in Unreal. But you probably want to import normals anyways because it affects the neck seam with the head mesh in game.

When import your model in UE , change the Normal Import Method from `Compute Normals` to  `Import Normals`

![Capture2](https://github.com/user-attachments/assets/cd5dd27d-b17d-482c-bb20-da7ad2b31848)

### Method 2: Merge splited vertices (by Salt)

When you export/import a model to unreal engine (or any game engine) the model is split along it's UV seams. If it wasn't split, the textures would stretch between UV islands from the vertices be in 2 different coordinates. When making the model it's safe to merge those seams, they were merged when the original artist worked on it.

Here's a video we made to show how to merge vertices in blender.

https://github.com/user-attachments/assets/c355b3fc-9eda-46c6-a800-a9b9e12d4673

> Select your model> Edit Mode> Press A(Select all)> Go Select> Select Loops> Select Boundary Loops>

![Capture](https://github.com/user-attachments/assets/8c4a76ad-3856-489b-870f-bd582504615e)

You will see all the unmerged vertices display in yellow.

To visualize merged and unmerged vertices with red color in Blender, you need to use Mark seam feature in Edit mode.

After boundary loops are selected, Ctrl + E and select Mark Seam. It will mark the unmerged vertices as red. 

![Capture5](https://github.com/user-attachments/assets/f2e6e31f-a378-4dbb-b031-d2ec20a6e81f)

After the seams are selected, You can do `Merge By Distance` for those selected vertices. If you want to be extra safe you could separate your model by material first.

> Select your model> Edit Mode> Press A to Select all> Go Select> Select Loops> Select Boundary Loops>

> Mesh> Merge> By Distance

![Capture3](https://github.com/user-attachments/assets/4e42c836-19db-4c4b-99c9-a2a4c03652c1)

### Method 3: Vertex Snapping twice (by Kirisame_Morisa)

![image](https://github.com/user-attachments/assets/a4aa25e8-c3bf-4815-9ae7-a35d032bc2f9)

You might have already done everything correct as said below but it still have seams when try to import a body to align with head in game.

> Imported to Blender using .uemodel>

> Exported with FBX Exporter Fixes (selected Face Smoothing under Geometry settings)>

> Imported to UE with 'Import Normals' enabled

This method essentially requires exporting and moving vertices twice. It might seem tedious, but it works. You need to have the head mesh in blender scene for reference.

This is the default positioning after importing the original body and head models without any modifications.

![image4](https://github.com/user-attachments/assets/8396556a-0890-45a2-b52d-223364301a65)


1. In Blender, enable Vertex Snapping and snap all torso vertices connected to the neck onto the neck vertices to ensure perfect alignment.


https://github.com/user-attachments/assets/04d04d19-00dd-4e6f-8253-5d265369dd33

An example of adjusted vertice position:

![image5](https://github.com/user-attachments/assets/dcca155a-b067-4c6d-816e-ab8b284a705f)

Export as FBX → Import to UE → Package the mod via standard workflow.

2. Place the packaged mod in the game's /Paks folder → Use FModel to extract this mod's mesh.

3. Re-import to Blender you will see the seam came back.

![image6](https://github.com/user-attachments/assets/9ff80ced-0013-4cbc-b767-db37670745be)

Repeat Step 1: Snap torso vertices to neck vertices again (You can see it's moved by -0.000234 mm)

![image7](https://github.com/user-attachments/assets/1dfa4c9f-e228-4285-930b-e50708df719b)

Export FBX and import to UE> Package

You will see the vertices still won't fully align, but the offset distance will be significantly smaller than the first attempt.

![image3](https://github.com/user-attachments/assets/4a883d6f-ea8e-401e-b515-37e04fa43767)

A proof that the first import doesn't applies the adjustment from vertex snapping, but the 2nd import saved the adjustment, you can extract the mod file once again and import the mesh back to blender. We will see the adjustment from your 2nd attempt is saved. 

![image7](https://github.com/user-attachments/assets/73e4cf57-eef8-4784-9bd9-567e2399470c)

As image showed the result is same as the second import, still shifted by -0.000234 mm 



