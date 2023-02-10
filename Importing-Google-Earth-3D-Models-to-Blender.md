This is the workflow for importing Architectural 3D models from Google Maps into Blender. You will need a couple of addons, [RenderDoc](https://renderdoc.org), and the [Maps Model Importer Addon](https://github.com/eliemichel/MapsModelsImporter) . You will also benefit from viewing this video: https://www.youtube.com/watch?v=F_XsmoZJmG8. 

Some experience with Blender is assumed for this document. 
**Important!** As of February 2023, you should use Renderdoc version **1.19** and Blender version **3.30**. You can have both the newest version of Blender and 3.30 by using the Blender launcher. 

## Setting Up RenderDoc
Something that is not noted in the linked video is that the "Enable Process Injection" setting needs to be enabled. Tools - Settings - General - Enable Process Injection

<img width="1921" alt="Google3d_1" src="https://user-images.githubusercontent.com/72935654/218142926-7f7aed18-17bd-4291-9ff4-dc8fe08c7d30.PNG">

## Setting up the Browser
This only works with a Chrominium browser (Chrome, Edge, Vivaldi)

You will need to create a shortcut, using the target: 

C:\Windows\System32\cmd.exe /c "SET RENDERDOC_HOOK_EGL=0 && START "" ^"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe^" --disable-gpu-sandbox --gpu-startup-dialog"

Replace the location of the program with their own. Shown below is mine. I use Vivaldi so it looks a bit different. 

<img width="294" alt="Google3d_2" src="https://user-images.githubusercontent.com/72935654/218142992-c29040ef-7501-4d19-81ca-eb2c2b1d6d14.PNG">

In RenderDox, go File- Inject into Process. Open the browser shortcut, if it works right you should be given a dialogue box with a number. Match the number with the RenderDoc list and choose "Inject". This process is a bit tricky and may cause some issues.  If you've done it right, and FPS readout should appear on your browser. 

<img width="723" alt="Google3d_3" src="https://user-images.githubusercontent.com/72935654/218143046-f88c6d28-b537-42d6-9b57-f156bee5b014.PNG">
<img width="384" alt="Google3d_4" src="https://user-images.githubusercontent.com/72935654/218143069-ce3a61d1-5ba0-4e40-8481-3a1f40f840e2.PNG">

Open up Goodle Earth in Browser and search for the site you want to extract. I've zoomed into the theatre district of Pompeii. In RenderDoc, you can press "Capture Frame(s) Immediately" to capture a file. It will take a moment to capture, 

<img width="1482" alt="Google3d_5" src="https://user-images.githubusercontent.com/72935654/218143326-a0ec8ae6-e60e-4e61-8b38-4001768b2f01.PNG">

Save the created file to a place you can find it. It will be saved as an .rdc file.

## RenderDoc to Blender
Open up Blender and install the Maps Model Importer addon through Addons - Preferences - Addons -Install. Once that is done you should see an added import option in the import menu. File-Import-Google Maps Data (.rdc). Find your .rdc file and import it. 

<img width="547" alt="Google3d_6" src="https://user-images.githubusercontent.com/72935654/218143376-a5a4c148-c476-4241-9c74-f6f5191670dd.png">

This may take a while, but eventually the Google 3D model will appear in Blender. If only part of the model is imported, don't worry! You may have to go back and try capturing again, try a different angle or zoom limit. The closer, the better fidelity. 

<img width="1921" alt="Google3d_7" src="https://user-images.githubusercontent.com/72935654/218143397-4bb20f30-899e-4663-a12b-618a28921e61.PNG">

The model will probably need a bit of cleanup, but should be nicely organized into easily-edited tiles. 

## Troubleshooting: 
- Make sure you are using the right software versions. Only Renderdoc 1.19 and Blender 3.30 are currently compatible