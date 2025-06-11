# Overview

> [!IMPORTANT]
> This document is scripted for people who already finished the guide of [Model Import](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models) for in game model. Now its time to learn how to import your custom model into the game.

> [!NOTE]
> Make sure you already have your target model extracted on your disk by following [Extracting Game Files](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Extracting-game-files).


# Workflow in Blender

## Preparation in Blender

> [!NOTE]
> Before you import your own custom model in blender scene, make sure you have imported your target model from the game in blender for replacement by following [Importing to Blender](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Models#importing-to-blender).

We will replace Planet Dive Suit (7th) as target model for tutorial. We will also include Eve's head mesh in blender for reference so your custom model for body replacement wont clip with her head in game. Unless you want to make head accessories or hats, you will also need her hair mesh for reference but we will skip it this time.

Body:

> CH_P_EVE_09 

Head:

> CH_P_EVE_Face_Jali3


### Step1: Importing custom model

### Step2: Posing custom model

### Step3: Sculpting custom model

### Step4: Rigging custom model

### Step5: Exporting custom model

Work in progress.


# Workflow in UE

Important file types:

> [!NOTE]
> We have already addressed most file types in previous pages for model and textures. Here is a short introduction of every file types. Each file has its own color as marker under preview to define their types in UE.

• Skeleton Mesh (Purple): Your main model with vertices, polygons etc. 

• Skeleton (Blue): Your models skeleton with bones that works as dominant factors of model's movements and scales. 

• Materials (Green): Your models material that contents info of how its gonna look when comes to textures in game. 

• Textures (Red): Your models texture that contents its native look such as base color, normal, roughness and MORE. 

• Animation Blueprints (Orange): Inbuild data for UE games control the animation of your Skeletal Mesh during simulation or gameplay. 

• PhysicsAsset (Yellow): Inbuild datas for UE games which control the physic of your Skeletal Mesh during simulation in game. 

## Preparation in UE

> [!NOTE]
> Before you import exported fbx in UE, make sure you finished your Uproject setting by following [Creating Uproject](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki/Creating-Uproject)

### Step 1: Import custom model

### Step 2: 

### Step 3:

Work in progress.

