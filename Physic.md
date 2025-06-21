# Overview
> [!IMPORTANT]
> In this document we will be scripting how to make physic with your custom model or modified in game model for Stellar Blade.
There are two different methods for Physic editing which are Cloth System(Apex/nvcloth) and Bone physic(Kawaii/AnimDynamics). However the game could be using chaoscloth and bone physic setting so its not actually separated topic when comes to how physics works in Stellar Blade.



## Required Tools & Plugin

For Cloth System it's an inbuild feature in UE which means you only need to have the engine installed.

For bone physic, currently we don't have kawaii addon working for Stellar Blade so we will be introducing AnimDynamics which is also an inbuild feature in UE.



# Workflow in Blender

## AnimDynamics

> [!NOTE]
> In Unreal Engine's AnimDynamics, bones are used as reference points for applying simulated physics to objects, such as accessories or clothing on a character. The AnimDynamics node allows you to select a bone on a skeletal mesh and apply dynamic motion to it, controlling how it reacts to the character's animation and other forces. For that to work in the first place, you would need to have your mesh assigned with bones for physics.

> *Example AP_CapeR02


https://github.com/user-attachments/assets/5cae5090-005a-4194-b6f6-18b4c5d431d1


As long the model have its physic part assigned with vertex weights and bones it will work in UE for AnimDynamics.



# Workflow in UE 

> [!NOTE]
> In UE game development, both AnimDynamics and cloth systems are used for creating realistic movement, but they serve different purposes. AnimDynamics is a low-performance physics solver for secondary animation, while cloth systems simulate the behavior of fabric, like clothing, often using more complex simulations. AnimDynamics is useful for items like necklaces or wires, while cloth systems are used for more complex, deformable objects like clothing.  You can also use both methods to reach the result you want for your mods.

## AnimDynamics 
> [!TIP]
> Here is a short introduction of every settings and options. Each options has its own roles within AnimDynamics in UE.

`Reference Point`: AnimDynamics uses a bone as a reference to determine where the dynamic motion should be applied. For example, you might select a character's arm bone as the reference for a dynamic shoulder pad. 

`Bounding Box`: You can define a bounding box around the selected bone to control the area where the physics simulation will be active. 

`Local Joint Offset`: This offset determines the reference point for the constraints applied to the dynamic object, relative to the selected bone's joint. 

`Constraint Settings`: You can adjust constraint settings like stiffness and damping to control how the dynamic object reacts to movement and collisions. 

`Dynamic Motion`: By adjusting these settings, you can create effects like clothing that reacts to wind or a character's movement, or a weapon that bounces realistically. 

`Continuous Dynamic Chains`: You can also use AnimDynamics to create continuous dynamic chains of bones, where the motion of one bone affects the motion of the next. 


Work in progress.




## Jiggle bone physic ( wrote by [Misberave](https://github.com/Misberave))

This is a tutorial on how to enable jiggle physics for breast and literally everything you want.

1. First you need to create an animation Blueprint on your mesh which will be assigned to the skeleton automatically ONLY, you cannot duplicate or reuse it for another skeleton later, it is strictly bound to the one you created it for. 

2. Then you create the nodes from the video(to be added), and one "Spring Controller" for each Bone you want to assign jiggle movement to.

The Jiggle will only affect the weight painted areas that are assigned to the bones

3. After that you set up the values. 

The Values for each Bone are as followed:

Spring Stiffness: 
The more, the stiffer

Spring Damping:
Damps the jiggle, the higher, the sooner the jiggle will end, the lower, the longer the jiggle will "swing"

Max Displacement: 
Determines how far awar from the bone the mesh will move away from, best to set it to 1,5-3 max.

For Breasts you should start with 400 stiffness, 10 Damping and 3 max displacement. Brings good results in lobby and then adjust from there.

These are the only settings you need to change. Keep in mind for ingame you need to crank up the damping alot more cause the movement is way more than in the lobby. I set it to 120 for my Squirrel Girl mod.

4. After you created the nodes, you can test the jiggle a bit when you press "Compile" in the left preview window multiple times, thats the only preview you get in the engine.

5. The last step is to add the Blueprint as "post processing animation blueprint" inside the settings for your Mesh.

Make sure you package the animation blueprint with your mod and thats it.

## Cloth System

Work in pogress.