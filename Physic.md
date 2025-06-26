# Overview
> [!IMPORTANT]
> In this document we will be scripting how to make physic with your custom model or modified in game model for Stellar Blade.
There are two different methods for Physic editing which are Cloth System(Apex/nvcloth) and Bone physic(Kawaii/AnimDynamics). However the game is using chaoscloth In Unreal Engine, cloth simulations can be attached to bones of a skeletal mesh using the Chaos Cloth system. There are also spring controller for jiggle physic which will be covered as well in this document.


## Required Tools & Plugin

For Cloth Simulation it's an inbuild feature in UE which means you only need to have the engine installed.

For bone physic, currently we don't have kawaii addon working for Stellar Blade so we will be introducing AnimDynamics which is also an inbuild feature in UE.

# Cloth Simulation

> [!NOTE]
> In UE game development, both AnimDynamics and cloth systems are used for creating realistic movement, but they serve different purposes. AnimDynamics is a low-performance physics solver for secondary animation, while cloth simulation simulate the behavior of fabric, like clothing, often using more complex simulations. AnimDynamics is useful for items like necklaces or wires, while cloth systems are used for more complex, deformable objects like clothing.  You can also use both methods to reach the result you want for your mods.

## Workflow in Blender

### For in game model

In game model often have every thing parented and weighted properly since the game use both bone and cloth system as a combination. We will use `CH_P_EVE_09` Diving Suit as example, the "wings" that were wrapped around the arms will lost its physic during reimport in UE since its using Chaos Cloth. We will manually paint the physic back on the wings in UE to show you how it works with cloth simulation.

### For custom model

You will need to have your "ready for physic" mesh pieces parented to the Armature. If its for a dress for example, You are going to add cloth physics to bottom of the dress in UE later. So, In blender you should assign weight with the correct vertex weights and bone on your dress since we need cloth physics below the hip '`Bip001-Pelvis`. That means your dress will follow the movement of your characters Hip bones.

![image](https://github.com/user-attachments/assets/62d9c507-9c37-47cd-a71e-786ee7591550)




## Workflow in UE

### For in game model

Once you imported model in UE, Double click on the skeleton mesh.

Select the mesh part you want to add cloth physic with> Right click and `Apply Clothing Data`> Select the PhysicAsset for your Skeleton Mesh.

Once its assigned with the Clothing Data, navigate to Clothing Tab and click `Activite Cloth Paint`

The paint value is the key to how the physic behaves in game. In tool settings, you can change Paint Value from `100` to `0`.  At the bottom of the wings it should be assigned with higher value since it doesn't attached to the body. From the top part of the wing it should have lower value since its getting attached and being closer to the actual body. For the part that gets straight attached to the body, you can leave it as not painted so it wont simulate with the cloth physic.

In visual we will use this image as example.

![image2](https://github.com/user-attachments/assets/11bd9a13-40e0-4adb-906e-024bf6b3ffd1)

Black is value 100 and white/grey is reduced weight. 

For the wings you can paint from bottom till the top for value `100` to `70` to `40` to `10` and so on.

Use value `10` to `0` where the cloth is directly attached to the body. Since it will have movement wrt to bones we don't need it to have cloth physics assigned. So the cloth physics will mostly be noticeable for the rest part of the wings.




### For custom model


Work in progress.






# Cloth System (Chaos Cloth)

> [!NOTE]
> The cloth system doesn't directly use bones for simulating cloth physics. Instead, it utilizes a particle-based system called Chaos Cloth, which simulates the behavior of cloth by treating it as a collection of interconnected particles. While bones are used for the underlying skeletal mesh and its animation, the cloth simulation itself is independent and interacts with the skeletal mesh through collision and influence. 

You can create a dummy mesh for the part that's gonna uses for Cloth System as cloth asset. Later we need to assign it to the Chaos Cloth component in UE.

By using Cloth System it allows for realistic draping and movement of clothing on animated characters. The process involves creating a cloth asset, configuring its properties, and then binding it to a specific bone or set of bones within the character's skeleton. 

### Step 1: Creating a Cloth Asset

Import or create a cloth mesh:

This can be a separate mesh or a part of an existing character mesh. 

Alternatively, use the Clothing Tools in the Editor:

This workflow enables direct authoring of clothing assets within the engine. 


### Step 2: Binding the Cloth to a Skeletal Mesh

Add a Chaos Cloth Component:

This component is added to the skeletal mesh actor in the level. 

Assign the Cloth Asset:

You select the cloth asset you created earlier and assign it to the Chaos Cloth component. 

Configure Collision:

You can set up collision between the cloth and other objects in the scene, including the character's own body. 

Adjust Simulation Parameters:

The Chaos Cloth component provides various parameters for controlling the cloth's behavior, such as stiffness, damping, and collision settings. 

### Step 3: Bone Binding

Define Bone Influence:

The cloth simulation can be influenced by specific bones in the skeletal mesh. This is typically done through skin weights, which define how much each bone affects the cloth's movement. 

Collision with Bones:

You can also set up collision between the cloth and individual bones, or groups of bones, to prevent the cloth from penetrating the character's body. 

### Step 4: Testing and Iteration

Simulate in Editor:

Use the editor's play mode to test the cloth simulation in real-time and make adjustments to the cloth asset or its parameters. 

Optimize for Performance:

Consider optimizing the simulation for performance, especially for real-time applications. Techniques like LOD (Level of Detail) and caching can help. 

By following these steps, you can effectively integrate cloth simulations into your UE projects, creating more realistic and dynamic character clothing for your mods. 

Work in progress.


# AnimDynamics

> [!NOTE]
> In Unreal Engine's AnimDynamics, bones are used as reference points for applying simulated physics to objects, such as accessories or clothing on a character. The AnimDynamics node allows you to select a bone on a skeletal mesh and apply dynamic motion to it, controlling how it reacts to the character's animation and other forces. For that to work in the first place, you would need to have your mesh assigned with bones for physics.

## Workflow in Blender

> *Example AP_CapeR02

https://github.com/user-attachments/assets/83afa606-f666-4343-9e31-df79f6ed7d18

AnimDynamics in UE relies on a character's existing bone structure to simulate dynamic secondary animations. It uses the bones as a framework for creating chains and applying constraints, allowing for realistic movement and collisions. As long the model have its "physics" part assigned with vertex weights and bones it will work in UE for AnimDynamics.


## Workflow in UE 

> [!TIP]
> Here is a short introduction of every settings and options. Each options has its own roles within AnimDynamics in UE.

`Reference Point`: AnimDynamics uses a bone as a reference to determine where the dynamic motion should be applied. For example, you might select a character's arm bone as the reference for a dynamic shoulder pad. 

`Bounding Box`: You can define a bounding box around the selected bone to control the area where the physics simulation will be active. 

`Local Joint Offset`: This offset determines the reference point for the constraints applied to the dynamic object, relative to the selected bone's joint. 

`Constraint Settings`: You can adjust constraint settings like stiffness and damping to control how the dynamic object reacts to movement and collisions. 

`Dynamic Motion`: By adjusting these settings, you can create effects like clothing that reacts to wind or a character's movement, or a weapon that bounces realistically. 

`Continuous Dynamic Chains`: You can also use AnimDynamics to create continuous dynamic chains of bones, where the motion of one bone affects the motion of the next. 


Work in progress.



# Spring Controller for Jiggle bone physic ( wrote by [Misberave](https://github.com/Misberave))

This is a tutorial on how to enable jiggle physics for breast and literally everything you want.

1) First you need to create an animation Blueprint on your mesh which will be assigned to the skeleton automatically ONLY, you cannot duplicate or reuse it for another skeleton later, it is strictly bound to the one you created it for. 

2) Then you create the nodes from the video(to be added), and one "Spring Controller" for each Bone you want to assign jiggle movement to.

The Jiggle will only affect the weight painted areas that are assigned to the bones

3) After that you set up the values. 

The Values for each Bone are as followed:

Spring Stiffness: 
The more, the stiffer

Spring Damping:
Damps the jiggle, the higher, the sooner the jiggle will end, the lower, the longer the jiggle will "swing"

Max Displacement: 
Determines how far awar from the bone the mesh will move away from, best to set it to 1,5-3 max.

For Breasts you should start with 400 stiffness, 10 Damping and 3 max displacement. Brings good results in lobby and then adjust from there.

These are the only settings you need to change. Keep in mind for ingame you need to crank up the damping alot more cause the movement is way more than in the lobby. I set it to 120 for my Squirrel Girl mod.

4) After you created the nodes, you can test the jiggle a bit when you press "Compile" in the left preview window multiple times, thats the only preview you get in the engine.

5) The last step is to add the Blueprint as "post processing animation blueprint" inside the settings for your Mesh.

Make sure you package the animation blueprint with your mod and thats it.
