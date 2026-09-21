
> [!IMPORTANT]
> We will mainly use Fmodel for model extraction with it's `.uemodel` format, since the extracted models from it supports fixes for serval known bugs during import while Umodel extraction gives neck seams by incorrect bone positions. We also use Fmodel for inpsecting asset details later on so definitely have it installed. 

## **Required Extraction Tools** 

• [FModel](https://github.com/4sval/FModel)

• AES key: Not Required.

• Mapping file (.usmap): [Full released Usmap](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/blob/main/4.26.2-0%2B%2B%2BUE4%2BRelease-4.26-SB-v1.4.1.usmap)

## **Extraction Settings**

### **Step 1: Input AES Key**

> [!TIP] 
> Skip this step for Stellar blade since the game doesn't requires it for Fmodel.

Launch Fmodel on your device.

> Click Directory > AES

![Capture](https://github.com/user-attachments/assets/2b747ec9-ae52-4d76-8761-aef89e93255b)

Copy the Key in the `Main static key` bar.

![Capture2](https://github.com/user-attachments/assets/c05a981f-e81f-4e23-869b-f7bee85a84b9)

### **Step 2: General Setting**

> Click Setting > General

![Capture3](https://github.com/user-attachments/assets/f7e9fa2b-071b-45cc-b3ed-df6f51f6beb9)

Archive Directory : Your game file location. example*D:\Steam\steamapps\common\StellarBladeDemo

UE versions : Change to `GAME_UE_4_26`

Local Mapping file : Enable the option by click in the box.

Mapping File Path : Locate it to where the usmap file is stored on your device.

### **Step 3: Model Setting**

> Click Setting > Model

![Capture](https://github.com/user-attachments/assets/1fb055e9-8014-4016-ac05-e027578494ad)

Model Export Directory: make it default or relocate it to where you find it best.

Mesh Format: Recommended to use `.uemodel` as extracted format.

Texture format: `TGA`

> [!WARNING]
> If you select `.psk ` for Mesh Format, you need to select `Don't Export Bone Sockets` for Socket Format.

![Capture2](https://github.com/user-attachments/assets/1e22718a-95ba-4fb4-8706-03d5e3fe976c)






> [!NOTE]
> If this is your first time launching the app then click ok on the setting menu. Your app should require a restart. If nothing happens it means your fmodel is updated and new setting is applied.

## Extraction Tips

Once app is restarted after setting changes or new launch:
> Click Archive

![Capture](https://github.com/user-attachments/assets/195555e8-6308-4439-800a-04a939727166)

You should be able to see name.pak and name.utoc

> Click the name.utoc folder section

There you can finally browse uassets from the game.

You can preview most meshes and textures by double click on the uasset. A new window will appear and content the output of the selected model.

If you want to extract any contents you looking for:

> Right Click on the subfolder that includes the model/texture.uasset>

![Capture2](https://github.com/user-attachments/assets/7afde785-8fdd-4f7b-b40c-a4a4f7c60a93)

> Click Save folder's packages Textures / Save folder's packages Models 

> Click Save folder's packages properties (.json) for materials

Go back to step 3 and find where your extracted file are located.

> [!WARNING]
> Make sure your Fmodel is always updated to the latest version to avoid unknown errors.


> [!IMPORTANT]
You can still use Umodel for extraction. Although it was not recommended for model extraction for modding Stellar Blade, If you are using PSK this app is still available.

## **Required Extraction Tools** 

• [Umodel](https://drive.google.com/file/d/1ZE4kHWepFYftUi5RkywnfsqqtoIyXKnS/view?usp=drive_link)

### **Step 1: Umodel Setting**
> [!WARNING]
> Make sure you have any mods removed from ~mods folder before you launch Umodel or it will extract your installed mod asset instead of the games.

Launch Umodel:

![Capture](https://github.com/user-attachments/assets/ad616261-a75e-4807-a4ec-38c09ae9439e)


Path to game files: `\Steam\steamapps\common\StellarBlade`

Tog on `Override game detection`

Engine: `Unreal Engine 4`  `Unreal Engine 4.26`

Press `Ok`

### **Step 1: Asset extraction**

Browse to the asset you looking for:

> Right click > Export folder content

![Capture2](https://github.com/user-attachments/assets/65e6b3b6-b8f7-458a-8c45-276164022455)

You can change export folder in your favor on your disk. Follow the setting in the image:

![Capture3](https://github.com/user-attachments/assets/7d6d569d-e1ec-4cce-873b-cde0e8f79cda)

Press `Ok`

You should be able to find extracted asset in the folder you selected from the setting.
