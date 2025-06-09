# Overview
Work in pogress.

# Workflow
A [video tutorial for modding audio](https://www.youtube.com/watch?v=06ep83RM37I) is available for those that prefer visual guides. 
Below will be the written version of this same guide.

## Setting up Unreal Engine
### 1. Download and install the [Epic Games Launcher](https://store.epicgames.com/en-US/download).
### 2. Once installed, open the Epic Games Launcher.
- On the left, click on the Unreal Engine section.
- At the top, you will see a "Library" tab. Click that.
### 3. Next to "Engine Versions", click the "+" sign.
- This will give you a little grey box with big numbers on it.
- Click the dropdown arrow next to those numbers, and select "4.26.2"
- Press the "Install" button. This will take some time to finish.
- Once finished, the "Install" button will change to "Launch". Click it.
### 4. Once Unreal Engine opens up, you will see a "Games" section. 
- Click it, then click "Next" on the bottom right.
- In the next screen, click "Blank", then click "Next" again.
- In the next screen, there are a bunch of boxes. On the left side, top-to-bottom, set them to:
- Blueprint; Maximum Quality; Raytracing Disabled
- On the right side, top-to-bottom, set them to:
- Desktop/Console; No Starter Content
### 5. At the bottom of this same screen, you will see a "Folder" section.
- Click the three dots "..." and choose a folder to place your project in
- Then, next to the "Folder" section, you will see a "Project Name" section.
- Type "SB" in here.
- Then press "Create Project"
### 6. Here, Unreal Engine will open it's workspace window
- At the bottom right-ish, you should see "View Options". Click It.
- Make sure "Show Localized Content" is checked.
- Now go to "Edit" on the top right of the window.
- Here, you will see "Editor Preferences". Click it.
- In here, on the left side under "General", you will see "Experimental". Click it.
- Under "User Interface", you will see "Allow ChunkID Assignment". Make sure it is checked.
- Now close this Editor Preferences window.
- Now go to "Edit" again, but this time click "Project Settings".
- Under "Project" click "Packaging"
- Make sure "Use Pak file", "Use Io Store", and "Generate Chunks" are checked.
- At the top, in the search bar, type "Cook Everything".
- You should see a setting that says "Cook Everything In the Content Directory".
- Make sure this is checked.
- Then, in the search bar, type "Additional".
- You should see a setting that says "Additional Asset Directories To Cook"
- Click the "+" next to this setting, and type "L10N" in the text field that appears.
- Once this is done, you can close this Project Settings window, and minimize the whole Unreal Engine window.

## Setting Up SoundKit_SB
### 1. Download and extract [SoundKit_SB](https://github.com/BruhLookAtThis/soundKit_SB/releases)
- Make sure the path you extract this tool into has no spaces in any folder names. For example:
- "D:\MyGames\StellarBladeStuff\soundKit_SB_v#.#.#" is good to go
- "D:\MyGames\Stellar Blade Stuff\soundKit_SB_v#.#.#" is **NOT** good, because "Stellar Blade Stuff" has spaces in it's name.
- Inside of the soundKit_SB_v#.#.# folder, you will see an "SMT_SB" folder. Go in there.