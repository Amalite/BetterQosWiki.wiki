## Now that you've come up with an idea of what you want your model to be, it's time to get started with creating your custom model!

For tutorial purposes, we'll be making **a saber** with **Blender**. So if you're looking to create a wall or block first, you might want to translate some of these steps into making those, but if not, that's fine too! Just be sure to follow along as you create your saber!

## If you don't know how to use Blender, you can learn the basics [here](https://github.com/Amalite/BetterQosWiki/wiki/Using-Blender).
## Opening Blender and Setting Up Your Scene
Time to open Blender and get started! Once you open Blender, you will see a splash screen pop up with a few options, you can either click outside of the box, or just click "General" under "New File"

<img src="https://github.com/Amalite/BetterQosWiki/assets/159964271/010f1bfc-2239-45ba-9216-5ca2b45d89a3" width="500">

From there, you'll have full access to Blender's tools we'll use to make models!

<img src="https://github.com/Amalite/BetterQosWiki/assets/159964271/ba574200-5709-4bd7-8eae-79bfb49a8e86" width="1000">

> If you see anything here that you don't find on your version of Blender, you might not be on the version I use (4.1), or I have an **addon** you can get online! For the sake of simplicity, we won't go over anything that requires an addon or extension to Blender that isn't already built-in.

***

# For this guide, we'll be making a saber based off of the design I came up with in the [Design Phase](https://github.com/Amalite/BetterQosWiki/wiki/Coming-Up-With-A-Design#what-is-your-model-going-to-look-like-when-its-finished), so follow along with your own design and use what I show you with your own saber!
## Step 1
### Delete the cube, camera, and light included with the new file
Don't worry! You can create them again later, but not having them in your scene can reduce the risk of accidentally exporting your model with them

<img src="https://github.com/user-attachments/assets/0c846ea8-8c82-4e42-a3d2-981ac9203ff1" width="1000">

<br/>
<br/>

## Step 2
### Add the template model, and move it to a good spot
In order to make your saber the right size, you need a template to get the size off of!
In Blender, click `File>Import>FBX`. This will open a window showing your files. Navigate to where you have your Qosmetics Project, and go to `Assets\Qosmetics\Models\`, from there, you should see a file named `Actual_good_template.fbx`. This is the saber template!

<img src="https://github.com/user-attachments/assets/8ca8a393-e5a4-47f9-92d0-ce1cb98b1df4" width="750">

> ### After that, you'll see that you now have the template in your scene, ready to use!
> <img src="https://github.com/user-attachments/assets/459a6e96-f4b1-4e34-b653-82e86acb7468" width="750">

> [!NOTE]
> When you import the template, they'll be found at the origin of the scene, just move the Hitbox and Shape models around to where you want!

> [!TIP]
> As a general rule of thumb, **_don't use the template in your saber_** unless you modify it in a significant way. **Try to be original!**

<br/>
<br/>

## Step 3
### Create a cylinder, and transform it into a handle
Click `Add>Mesh>Cylinder` to create a cylinder in your scene, and then, opening the `Add Cylinder` dropdown box, move around the sliders for **height**, **radius**, **location**, and **rotation** until the cylinder is the **right size** to be your saber's **handle**!
> [!IMPORTANT]
> If you **accidentally click away** from the dropdown box, you'll can still change ***most*** of these values! Just use the **Move**, **Scale**, and **Rotate** tools!
<img src="https://github.com/user-attachments/assets/cf3f6c3e-28a2-412f-a46f-043897bd2bd2" width="750">

> [!CAUTION]
> Be careful with changing the **Vertices** value! This determines **how many sides your cylinder will have**; the higher the number, the more sides. While this may seem good to turn up to as high as possible, **high values can seriously impact performance**. Keep it to the default **32** or even **16**! We'll show you a neat trick for making your models appear smooth later.

<br/>
<br/>

## Step 4
### Make the blade by extruding the front of the cylinder
Going into the **Modeling Tab**, select one side of a cylinder's **vertices**, and select the **Extrude Tool**, with it, move the yellow circle just a bit to extrude the vertices, then, selecting the **Scale** Tool, **shrink the vertices** until you have the **blade's width** that you want to have
> [!NOTE]
> Before **using the Scale tool**, open the dropdown box when extruding and set the newly created vertices' positions to `0`, this will move your created verts to the same exact spot where the original vertices are. This will prevent a **"slope"** being created when you then shrink them!

<img src="https://github.com/user-attachments/assets/d9cb7e50-ccbd-4dcd-8f7e-dc81166c520b" width="750">
<img src="https://github.com/user-attachments/assets/30412f04-f9a5-48ea-84e5-5accd7aebf63" width="750">

Then, use the **Extrude Tool** again to make the length of the blade. If you want, you can repeat this step over and over to achieve a "Police Baton"-like design, with the blade getting incrementally thinner towards the end, or skip the note step to create a **needle blade**!

<br/>

> [!TIP]
> ### Shortcuts!
> To speed up production, you can use `C` to enter **Circle Select** mode, allowing you to select vertices with a circular selection tool. Then, press `E` to use the **Extrude Tool**, **click without moving your mouse** to keep them in the same spot, and then `S` to use the **Scale Tool** to shrink them down before pressing `E` again to extrude outwards!
>
> *If all of that sounds too complex for you, that's **OK**, just watch this video to simplify things down!*
> 
> https://github.com/user-attachments/assets/4e44f42a-9b4c-46dc-8d87-48cecc872eb1