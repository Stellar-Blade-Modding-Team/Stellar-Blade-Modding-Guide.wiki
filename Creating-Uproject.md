> [!IMPORTANT]
> To make a mod for Stellar Blade you need to make an Unreal Engine Project (.uproj).

> [!Warning]
> Before you continue, make sure you installed Visual Studio and components following by this [page](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-for-unreal-engine?application_version=4.27). Otherwise UE wont be able to build package later.


## Step 1: Installing Unreal Engine 

> [!NOTE]
> Install the [Epic Game Launcher](https://store.epicgames.com/en-US/download) and install UE 4.26 under the Unreal Engine Tab

Go `Library` tab. Click on the Plus and choose `4.26` from the list on the new Entry it generated. Click `Install`.

![Capture](https://github.com/user-attachments/assets/d7b34ecc-410c-4e48-bde4-dd632483773a)

Keep only the following options togged on.

![Capture2](https://github.com/user-attachments/assets/660653ad-6009-4baa-a57e-f836b6584609)

> [!TIP] 
> You can go back to Epic launcher and change these options anytime.

After installing is completed you can launch the UE.

## Step 2: Creating Uproject
Create a new project inside the Launcher with following steps:

> New Project Categories: Games >

> Select Template: Blank

![Capture](https://github.com/user-attachments/assets/416d0a64-62a5-4366-8995-f080cb3695a2)

![Capture2](https://github.com/user-attachments/assets/12a0a0da-2f6b-4edc-b21f-f2928fa791aa)


In Project Setting window: 

> Select a location for your project to be stored on your disk.

> Name the project anything you like. Here we just name it "SB" as example.

![grafik](https://github.com/user-attachments/assets/d9f55052-f288-4a32-820d-06d5556da1c6)



Click `Create Project` and wait for the project to be loaded.

> [!TIP] 
> If the project accidently named wrong and you want to rename it, simply close your project first then delete "Intermediaate" and "Saved" folder, then launch the project.

## Step 3: Project Settings

Once the uproject window is loaded you need to change few settings inside Project Settings.

> Go Edit > Project settings

![Capture](https://github.com/user-attachments/assets/25158c9b-70a9-4316-af8c-ade7d9ccaf75)

> [!NOTE]
> Stellar Blade is an iostored UE game. You also need to enable Generate Chunks feature for later [Mod Packaging](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Packaging-Mods)

In packaging section :

Tog on `Generate Chunks`

Tog on `Use Iostore`

Tog on `Cook Everything in the project content directory(ignore list of maps below)`

> [!TIP]
> If you wanna zoom in image, right click on image and open image in new tab.

![Capture2](https://github.com/user-attachments/assets/89d6e63a-6499-42c7-a419-c23f052c2c20)

![Capture](https://github.com/user-attachments/assets/18ac964b-3d4b-4e3d-8f6a-7a3e4c695708)

Tog on `Allow chunk ID assignment` feature in editor preferences. This will allow you to do manual Chunk ID assignment for your asset in UE.

> Edit> Editor Preference> search chunk in search-bar> General Experimental > Tog on "Allow Chunk ID Assignment"

![Capture11](https://github.com/user-attachments/assets/39c3f20e-394d-44f5-91ee-58d3a8f320fe)

Next you want to delete existed StarterContent in project:

> File> New level> Select Default in the New level window

![Capture23](https://github.com/user-attachments/assets/dfe9ebe7-19aa-4695-99c8-8d12b489a0c1)

Then you can delete the `StarterContent` folder without getting stopped by UE with a notification of "Unable to delete level while it is opened".

![Capture3](https://github.com/user-attachments/assets/c5ee51a2-d894-44c7-9227-d556738fb098)

> Now go Edit> Plugins and type in VR in searchbar> Disable Steam VR and Oculus VR

![Capture](https://github.com/user-attachments/assets/093301b8-3c01-427f-837d-b22dbca048bb)

Once done just save and close all setting windows. Now you are ready for your Stellar Blade modding journey.

This is the same workflow game developers use to make Unreal Engine games. You should think as the Mod you gonna create is a small fragment you are adding to the existing game.

> [!NOTE]
> Next you can begin to setup your mod inside the Engine. More details in [Importing asset in UE](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#importing-to-ue).





