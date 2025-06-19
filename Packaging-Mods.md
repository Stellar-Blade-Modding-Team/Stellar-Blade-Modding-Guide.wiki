> [!IMPORTANT]
> There are two methods to package mods, cooking for windows and then use retoc to create the mod archives, or package directly as archives from the engine.
For Stellar Blade we currently only use the Packaging process until Retoc will work with the game.

## Step 1: PrimaryAssetLabel

To turn your assets inside UE into a mod (.utoc.ucas.pak), first you need to create an `DataAsset` and choose `PrimaryAssetLabel` from the list.
You can create it in the folder where your model is for easier review, but technically it can be anywhere you want.

> Click Add/Import> Miscellaneous> Date Asset >PrimaryAssetLabel

![image34](https://github.com/user-attachments/assets/95b7ddd8-0bc8-4959-ba1c-450abff26173)

Set `priority` to `1` ( default value `0` has been proved to be working but just in case)

Then you put in a ChunkID which can be anything except the ID the Game already uses for example chunk ID: `96`

Set `Cook Rule` to `Always Cook` and add your Assets in the List under `Explicit Assets` like this:

![452870140-39820308-f1d8-4fff-b718-ee4835af1aee2](https://github.com/user-attachments/assets/150e2bd9-d58b-447a-b7ee-cb56f36431c7)

Click `+` button under Explicit Assets section to add each imported assets you need.

Click `Save` in PrimaryAssetLabel window.

Click `Save All` in UE.

> [!WARNING]
> You should not have Skeleton included in PrimaryAssetlLabel. You should only have asset you wanna replace to be assigned in label for example textures, models(Skeleton mesh). If you didn't work on any materials in UE then don't assign it either. If you didn't need a custom PhysicsAsset then you can delete the PhysicsAsset in UE or leave it as not assigned with it's original name from import. If you are not using koenji's InvertFix AnimBP then dont assign Animation Blueprint.

> Skeleton Mesh(purple) : Assign

> Skeleton(blue): Don't assign

> Textures(red): Assign

> AnimBP(orange): Don't assign if it's dummy AnimBP. Assign only if you are using koenji's [InvertFix AnimBP](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#install-fixed-animbp-for-your-project).

> PhysicsAsset(yellow): Assign if customized.

> Material(green):Assign only if modified.

## Step 2(Optional): Assign to Chunk

Alternatively you can still do manual chunk ID assigning even after finishing PrimaryAssetLabel to ensure you won't encounter random error. You can skip this step if no error encountered when launch the game.

Right click on your modified asset> `Assign Action`> `Assign to Chunk`> set a number that's the same as in your PrimaryAssetLabel> `Save all`

![Capture](https://github.com/user-attachments/assets/422cc160-c96a-4549-8c74-3daca4d00e2c)
![Capture2](https://github.com/user-attachments/assets/07d0b9eb-3f02-4f3b-a73e-ffd30975426e)

> [!WARNING]
> Don't assign Chunk ID with Skeleton but your model(Skeleton Mesh) and textures . It's not necessary to assign PhysicsAsset if you didn't swap any models or have it customized. If you haven't modified material assets then don't assign it either. If you are not using koenji's InvertFix AnimBP then dont assign Animation Blueprint.

> Skeleton Mesh(purple) : Assign

> Skeleton(blue): Don't assign

> Textures(red): Assign

> AnimBP(orange): Don't assign if it's dummy AnimBP. Assign only if you are using koenji's [InvertFix AnimBP](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#install-fixed-animbp-for-your-project).

> PhysicsAsset(yellow): Assign if customized.

> Material(green):Assign only if modified.

Click `Save All`  in your uproject after all sets up to apply the changes before packaging.

## Step 3: Packaging Project

Go to `File`> `Packaging Project`> `Windows`, choose an output folder and it will create pakchunk files for each ChunkID that exists in your project, you can set multiple up by creating multiple DataAssets.

![grafik](https://github.com/user-attachments/assets/1fd82485-d856-4bd6-842a-3621eca6f02f)

> [!TIP]
> To automate this process of packaging and [installing](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Installing-Mods), you can use [PRMZL](https://github.com/Misberave/UE-Mod-PRMZL/tree/Stellar-Blade), a batch script that after setting up with all the paths will Pack>Rename>Move>optionally zip and launch the game. Upon your experimenting and editing, You can save the changed results in the Engine, run the batch and wait for the Game to boot up.

Alternatively we might add more details of Installation if later when Custom Engine is updated for Stellar Blade. Stay Tuned. For now you can use the [Epic Launcher version](https://store.epicgames.com/en-US/download) for the entire mod packaging process.

> [!NOTE]
> Next we will move on to the step of [Installing Mods](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Installing-Mods)
