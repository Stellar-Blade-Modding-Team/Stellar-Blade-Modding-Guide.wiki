> [!IMPORTANT]
> We will manually use Fmodel since its required for uemodel format mesh extraction. It will also work for most file type extraction.

## **Required Extraction Tools** 

• [FModel](https://github.com/4sval/FModel)

• AES key: Not Required.

• Mapping file (.usmap): [Full released Usmap](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/blob/main/StellarBlade_1.1.0.usmap)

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

> Click Save folder's packages textures / Save folder's packages models 

> Click Save folder's packages properties (.json) for material.uasset

Go back to step 3 and find where your extracted file are located.

> [!WARNING]
> Make sure your Fmodel is always updated to the latest version to avoid unknown errors.


