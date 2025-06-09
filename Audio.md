# Overview
Work in pogress.

# Workflow
A [video tutorial for modding audio](https://www.youtube.com/watch?v=06ep83RM37I) is available for those that prefer visual guides. 
Below will be the written version of this same guide.

## Setting up Unreal Engine 
(Skip To #6 If You Setup UE 4.26.2 Already)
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
(Guide Is Currently Based Off Of SoundKit Version 0.0.1)
### 1. Download and extract [SoundKit_SB](https://github.com/BruhLookAtThis/soundKit_SB/releases)
- Make sure the path you extract this tool into has no spaces in any folder names. For example:
- "D:\MyGames\StellarBladeStuff\soundKit_SB_v#.#.#" is good to go.
- "D:\MyGames\Stellar Blade Stuff\soundKit_SB_v#.#.#" is **NOT** good, because "Stellar Blade Stuff" has spaces in it's name.
- Inside of the soundKit_SB_v#.#.# folder, you will see an "SMT_SB" folder. Go in there.
- You should see 3 files and 1 folder (subject to change in the future).
- The 3 files should be a .json file, a .bat file, and a .ps1 file.
- The INSTRUCTIONS .json contains steps on how to get the script going/troubleshooting. I will list a few warnings here.
> If you do NOT see the ".json", ".bat", or ".ps1" parts of those file's names, Google "How to view file extensions" and follow the instructions for your OS version (Windows 10, Windows 11, etc).
- Next, double click the .bat file. This should open up a black CMD window, which we will call the "terminal".
> If you just see the Terminal pop open then close immediately, then either your folder paths have spaces in their names, or your Execution Policy is set to "Restricted".
> For the latter issue, Google "How to change execution policy", then follow the instructions to set it to "Unrestricted".
- This step should not be necessary, since the .bat file has a command within it to ignore Execution Policy settings, but I'm leaving this info here just in case.
- If you successfully opened the Terminal, you should see an Option "0" under "CORE FUNCTIONS". 
- At the bottom of the Terminal, it says "Please select an option". Type "0" here. then press Enter.
- This will take you to a screen with some instructions to prepare game files for extraction. 
> **(I am currently in the midst of adding sub-options to this screen, I will update this guide when that is finished)**
- Navigate to your Stellar Blade game folder, then look for the "Paks" folder in there.
- This can be easily found by opening Steam, right clicking the Stellar Blade game, going to "Manage", and clicking "Browse Local Files".
- The game's folder will popup. From here, go to "SB>Content". Here you will see the "Paks" folder.
- Make sure there are **NO** mods in this folder. It must only contain the base game files.
> **(Only exception is if you are specifically trying to extract sound files from an already-made mod (This should work in theory, havent tested it myself though)**
- Now drag your whole "Paks" folder into the "0-Ignore-This-Folder-(PAKs)" folder thats inside of the "0_EXTRAS" folder in SMT_SB.
- Once placed, go back to the Terminal and press "Enter" (You may need to click on the Terminal first, and then press Enter).
- The script will begin processing. (The time it takes varies per computer, but a 7800X3D CPU took about 1 minute to finish)
- Once finished, you should see a message at the bottom of the terminal instructing you to move the "Paks" folder back to where you got it from. Do this, or your game wont run (obviously).
> **Each time the game updates (and likely adds new content), you will want to redo this Option 0 process again so you can get the latest sound files**

## Exploring Game Files In SoundKit
- Now, in the SMT_SB folder, you should see a "0-BASE-GAME-Files-Will-Be-Here" folder.
- This is where your game's sound files were extracted to during the Option 0 process you just did.
- However, the files will all be in uasset/uexp format, which you cannot listen to with (standard) audio players.
> **The next update to sounndKit will allow Option 0 to extract the game files directly to wav format to avoid this issue.**
- Before moving on to converting these to .wav files, I will do a quick overview of the folders.
- So, inside of "0-BASE-GAME-Files-Will-Be-Here" will be a "Sound" folder and an "L10N" folder.
- Inside of the "Sound" folder are all of the Sound Effects in the game, so things like:
- Footsteps; Lightning; Explosions; Monster Grunts; Raindrops. These are Sound Effects.
- Additionally, the "Sound" folder will contain the voice acting files for the DEFAULT language of Stellar Blade: Korean.
- For example, Eve's voice lines for when she does an attack or dies are located in "Sound\Dialogue\ActionVoice\Eve\".
- Now, Inside of the "L10N" folder are all of the voice acting files for every other language.
- For example, Adam's voices line for Eidos 7 interactions/custscenes are located in "L10N\en\Sound\Dialogue\Eidos\Adam".
- Now that you got the gist, let's move on to actually converting these uasset/uexps into listenable .wav files

## Converting Game Files Into .Wav Files

### (To Be Continued, Watch The Video Tutorial In The Meantime)