
## Installing and using Blender
This user guide assumes some very basic knowledge of Blender, mostly how to use the selection and transform tools for moving around the blocks. I recommend using [Blender Launcher](https://dotbow.github.io/Blender-Launcher/), a standalone launcher and version manager for Blender builds. 

Should you need it, the Blender Foundation provides a [Blender Fundamentals course](https://www.youtube.com/playlist?list=PLa1F2ddGya_-UvuAqHAksYnB0qL9yWDO6) . I recommend watching the first four videos in the playlist. DOMUS is intended to function as a sort of "digital lego", with users only needing to fit pieces into place. It will also be useful to familiarize yourself with the transform and scale tools in the tools bar, as precise numerical scaling and transforming is often the best approach for constructing buildings. 

The most important shortcuts you will need to know are: 

<img width="114" alt="DOMUS_user_guide5" src="https://user-images.githubusercontent.com/72935654/217952903-a792473e-7962-41fd-9587-f49ab50730bc.png">
<img width="365" alt="DOMUS_user_guide1" src="https://user-images.githubusercontent.com/72935654/217952926-ef42799e-366d-49a3-add5-0f0434f98cef.png">

## Basic Building Blocks
The default wall sections (the blocks with no windows) provided in DOMUS are scaled to 9x1.84x10 feet. This number was loosely determined through observation from visits to Pompeii and Ostia Antica. The rest of the shapes vary in dimensions, but most of the blocks maintain an X width of 9 feet. This is what will most often be changed, as you can use a single block to represent a larger piece of wall. 

<img width="1076" alt="2 8 23_Update_1" src="https://user-images.githubusercontent.com/72935654/217952957-219d84a2-e30f-4733-93a6-a75fd9d5bb5c.png">

When moving the blocks, you can use the Snapping settings to align the blocks together. Testing has shown that these settings work best (if you don't know what any of this means, just copy the image). 
Transform Orientation: Global, Transform Pivot Point: Bounding Box, Snap: On (Blue), Snap to: Closest Edge OR Increment (try both and see which one you prefer).

<img width="191" alt="DOMUS_user_guide3" src="https://user-images.githubusercontent.com/72935654/217953009-506afd83-fef4-4b3a-9387-926304a4fdb4.png">

You can use the floorplan of a house to recreate it. Sites such as [Ostia Antica](https://www.ostia-antica.org/map/plan4.htm) occasionally provide the street and floorplans of their sites in an easily accessible form, and for sites like Pompeii many floor plans can be found on [Wikipedia Image Commons](https://commons.wikimedia.org/wiki/Category:Plans_of_ancient_Roman_houses_in_Pompeii). You can also just manually observe architectural features using Google Street view. To import an "empty" image, you can user Shift + A, Image, Reference, and select an image file from your computer. 

<img width="671" alt="DOMUS_user_guide4" src="https://user-images.githubusercontent.com/72935654/217953033-ac8cd863-7fa7-4e0d-81e6-411abfe45c36.png">

If you need heights and references, you can import 3D models from Google maps using this process: [[VisArch Supplement_Google Earth to Blender]]. You can also just manually observe architectural features using Google Street view. 

<img width="850" alt="DOMUS_user_guide6" src="https://user-images.githubusercontent.com/72935654/217953048-7ff2cde5-0563-4dc7-a525-87ca443755f5.png">

There is an expanding selection of architectural features and Roman designs, with continuous research and modeling being done to expand the pack. 
## Array Blocks and Roof Tiles
Imbrex and Tegula rooftops were created based on a simple system of interlocking pieces, which can be assembled in a variety of ways. The basic line of Four Imbrex, Four Tegular has had an array modifier applied, allowing for it to be extended by any amount of rows. The values of the array modifier can be tweaked to change the offset of tile rows (see render below).  I have also provided angled sections, set to be updated with less clipping at a later time. Individual tiles have also been provided for experiments and gap filling. 

<img width="1057" alt="DOMUS_Phase1_Rooves" src="https://user-images.githubusercontent.com/72935654/218142593-7baa598e-c3ef-44dc-b8f9-5d720d37eca0.png">


The array modifier can be tricky to align and getting rooves properly aligned will likely be the biggest challenge for new blender users using this pack. Also provided is a block with an array modifier. The default block is exactly one foot high, therefore each time the array count is increased (on the default settings provided), the wall gets higher by a foot each time. Also included are UV offset settings, making sure that the textures do not "tile".

<img width="707" alt="DOMUS_user_guide8" src="https://user-images.githubusercontent.com/72935654/218142515-b5958ff9-d8cb-4624-addc-d843b8c9241b.png">

## Columns
 Finally, the system currently comes with a Doric/Tuscan style (just remove the base for a Tuscan style), an Ionic/Scrolled style, and my best attempt to sculpt a Corinthian style. There are three body types: Column flat, Column fluted, and square carved. Each column body can be used with either cap. The bodies have an array modifier should extra sections be needed. Just move the cap section up with the increased length. Note: Once you have placed a column is is recommended that you apply all modifiers and join the column into a single object. More column styles to come. 
 
<img width="965" alt="DOMUS_user_guide9" src="https://user-images.githubusercontent.com/72935654/218146434-2418989c-fd92-413f-8ed6-5ea507d6427c.png">

## Textures
Each block has a series of up to three texture nodes. The "outside" blocks have nodes for controlling the color of the exterior trim (red by default), the color of the plastered wall, and the color of the brick or wooden trims. You can change the texture each node by selecting the dropdown menu (circled in red). To see what each texture looks like, an array of spheres has been provided with each of the current textures (see above image). These spheres are also named after the texture to assist with your selection. Each piece has been individually UV-unwrapped, although you can make modifications by manually [UV Unwrapping](https://www.youtube.com/watch?v=Y7M-B6xnaEM&list=PLa1F2ddGya_-UvuAqHAksYnB0qL9yWDO6&index=19) the pieces (no recommended for inexperienced Blender users. 

<img width="336" alt="DOMUS_user_guide2" src="https://user-images.githubusercontent.com/72935654/217953082-e606b513-175b-467e-a614-dc98994ac5f4.png">

For those looking to set up their own textures, I recommend [Ambient CG](ambientcg.com/) and [Poly Haven](https://polyhaven.com) to source your textures, or you can set up textures using a map like this. All of the textures within the pack were sourced from the aforementioned sources, and are covered under a CC0 License.  Custom texturing is not currently within the skillset of the modeling team. 

<img width="1163" alt="DOMUS_user_guide7" src="https://user-images.githubusercontent.com/72935654/217953102-f93641ce-830d-4ffd-8616-97c013eb4d16.png">
