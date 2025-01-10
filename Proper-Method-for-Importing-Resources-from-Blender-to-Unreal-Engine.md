# Proper Method for Importing Resources from Blender to Unreal Engine

This page explains the proper method to import from Blender to Unreal Engine using FBX.

### **Before Starting**:

In Unreal Engine, models and animations must be imported separately.

However, before exporting a model from Blender as an FBX, all the animations you plan to use should already exist in Blender.

If you add new animations to the model in Blender after exporting it as an FBX, it may cause issues with the animations.

Keep this in mind as you follow the instructions below.



## 1. Preparation in Blender

### 1.1. Blender Settings

In Blender's Units, set the Unit System to Metric and the Unit Scale to `0.01`.

![unit](https://github.com/user-attachments/assets/0d374310-97df-423f-9c03-089d04cdef08)

Blender uses **meters**, but Unreal Engine uses **centimeters**, so this fixes scaling issues.



### 1.2. Importing Resources into Blender

Import the model and animations you plan to use into Blender. All animations should be ready at this stage.

![import_resources](https://github.com/user-attachments/assets/20e73f61-d7ce-4c5d-ad9a-e955d2bf5447)



### 1.3. Joining Meshes

Select all the separated meshes of the model, right-click, and choose Join.

![join_meshes](https://github.com/user-attachments/assets/ae8f9f87-7d8c-4567-9605-1fded1d758b7)



### 1.4. Setting Object Names (Optional but Recommended)

It is not mandatory, but it's recommended to name the armature object as `root`.

![naming](https://github.com/user-attachments/assets/c57ca180-8e50-4885-8beb-59e63e133d34)

There is no need to rename the mesh object. In Unreal Engine, the model will take the name of the FBX file during import.



### 1.5. Adjusting Scale

Set the armature object's scale to `2.54`.
This value converts **1 inch** to **centimeters**.

![scale_armature](https://github.com/user-attachments/assets/6b3e1371-fbc0-4843-8e34-6ecdbcf438d4)

After adjusting the scale, select both the armature and the mesh, then press `Ctrl + A` to apply the scale.

![apply_scale](https://github.com/user-attachments/assets/9891250b-18ac-4258-b2b2-ae612da9684e)

Applying the scale to the armature might cause animation issues.
This problem can be fixed later in Unreal Engine, so proceed as is.

**Note**: After applying the scale, importing new animations to the armature might cause problems.





## 2. Exporting Resources from Blender

### 2.1. Resetting Armature Pose

Remove an animation assigned to the armature.

![remove_anim](https://github.com/user-attachments/assets/6970c2cd-011b-4330-a7ba-0f7cd01ffc69)

In Pose Mode, after selecting all bones, press `Alt + G`, `Alt + R`, and `Alt + S` to reset the position, rotation, and scale of the bones.

![reset_pose](https://github.com/user-attachments/assets/83e27ac7-c136-4fb6-a129-dc0ece7ccf69)



### 2.2. Exporting the Model

Go to File -> Export -> FBX and set the export options as shown in the image below. Make sure the animation option is unchecked.

![mesh_export_options](https://github.com/user-attachments/assets/f93eceb3-ca61-4a1e-9838-3e7f71dac0ae)

### 2.3. Exporting Animations

Assign the animation to the armature and export it as an FBX. Check the animation option in the export settings and export as a separate file.

![export_animation](https://github.com/user-attachments/assets/393082e1-13fd-4284-8897-5c62abd5c5a8)



## 3. Importing Resources into Unreal Engine

### 3.1. Importing the Model FBX

Import the model FBX file into Unreal Engine.

![import_to_ue](https://github.com/user-attachments/assets/b5ca630a-b956-4085-87cc-0731bc23cff5)

Set Skeleton to `None` in the import options to avoid import errors.

![no_skeleton](https://github.com/user-attachments/assets/b0a03452-ae08-4dd2-9eb5-6284f9ae63af)

### 3.2. Importing the Animation FBX

When importing animations, check `Import Only Animations` in the import options, and specify the Skeleton created when importing the model.

![import_animation](https://github.com/user-attachments/assets/a3143eaa-25a5-4564-91cb-f4cc0da50e8d)




## 4. Fixing Animations

Adjusting the armature scale in Blender caused issues with animations.
Fix these animations in Unreal Engine using a plugin.

![fix_animation](https://github.com/user-attachments/assets/995a17fc-b3d8-406e-b2a0-c3791ea3b551)

Select the animations to be fixed in the **Content Browser**, set the scale to `2.54` in the plugin's **Modify Animations**, and click the **Modify Animations** button.

![compare](https://github.com/user-attachments/assets/2ad64aaf-ab3b-4301-83cd-9cfa28a49d29)

[Animation Comparison. Left: Before Fix, Right: After Fix]

