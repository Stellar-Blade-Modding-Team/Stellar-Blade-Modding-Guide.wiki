> [!IMPORTANT]
> Once the progression is done for [Mod Packaging](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods), We need to install the packaged mod files for the game.

## Step 1: Find Your Mod

Relocate to your output folder. 

You will find the chunk-assigned results in: 

> \WindowsNoEditor\ProjectName\Content\Paks



![450891355-668be03b-4acf-4c28-acd6-3794f063a5ad](https://github.com/user-attachments/assets/59863c53-b9bd-457e-ad36-07018e527a3e)

There should be total 3 files which are: 

> pakchunk[YourChunkID]-WindowsNoEditor.pak

> pakchunk[YourChunkID]-WindowsNoEditor.utoc

> pakchunk[YourChunkID]-WindowsNoEditor.ucas

> [!NOTE]
> What you found are the pakchunks you set up with UE which are the completed mod files.

## Step 2: Rename Your Mod
Rename the files in your favor with `_P` at the end of its name, for all 3 files. This action will cause the game to load mod files and assign it into your Game Directory.

*Example:

> TestMod_P.pak

> TestMod_P.utoc

> TestMod_P.ucas

## Step 3: Install Your Mod
Copy the 3 files from the build folder into the game's Paks folder.
You can create a new subfolder inside of the Paks folder and name it `~mods`. Move your files inside of the new subfolder.

![450893218-47004f56-aa7a-40b8-9df2-3a639af7d885](https://github.com/user-attachments/assets/cf391b87-8679-4418-aa4a-41ffb780d205)

*Example:

> D:\Steam\steamapps\common\StellarBladeDemo\SB\Content\Paks\ ~mods

> [!CAUTION]
> Don't install more multiple mods that replaced the same asset in the game or it will conflict.

