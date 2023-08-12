### First steps
	
- Due to the nature of SRT, the project file from where executed will be slightly modified and saved. SRT automatically detects any failure on its processes, and shows a button to fix them (if is the case). Anyway, it is A GOOD PRACTICE to duplicate your original project (to have a backup of it) before use SRT.

- If it is a new project, save it before use SRT.


### Split Render
	
- Set your scene settings as usual (file format, resolution, start and end frames, passes, etc)

![SRT_01](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/1d2d11d6-e347-4031-af2b-deb14b050e0c)

- Click Enable SRT button in add-on preferences

![SRT_02](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/96fd68df-c79e-42a1-bfac-fd7fedf7c170)

- Select "Split Render" method

- Select number of splits (I've managed to render a 16k image with 6 splits in an AMD RADEON 570 4GB, but it depends on the complexity of the project too)
	(NOTE: the more splits, the more time will need to finish the image)

![SRT_03](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/307ced70-f785-42a8-825f-77d2b104d096)

- And click Render image or Render animation button

![SRT_04](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/57de9bc8-1d37-4a29-99d0-454fef8e6dca)

- You can separate passes into different files (Only OpenEXR Multilayer format) by enabling Separate layers
- You can enable Use Blender's output, to render files where you want (if output is a folder, the name of files will be "srt_xxxx.xxx")
- You can enable Don't delete cropped files to preserve split files - ???

![SRT_05](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/04fb19e4-8443-43bc-979a-df63968b2361)




### Animated border	

- Set your scene settings as usual (file format, resolution, start and end frames, passes, etc).

![SRT_01](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/1d2d11d6-e347-4031-af2b-deb14b050e0c)

- Click Enable SRT button in add-on preferences

- Select "Animated Border" method

![SRT_06](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/88df9379-e095-4007-a862-f8e9d2d4b5e2)

- Jump to the frame where you want to add a key, expand Animated border settings tab, set the crop region to your liking, and press Add keyframe button.

![SRT_07](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/9ea95fe8-e441-471a-b24a-51c5c2ea5de5)

- You need at least 2 keyframes (obviously) to Bake the animation (in order to setup all frames between keyframes). 

- Once created, press "Bake animation" and wait until it finishes the process.

![SRT_08](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/cc1cac29-e328-4fc7-aea9-da9ce3f64913)

- Now you can press Render animated border button (it will render from start frame to end frame)

![SRT_09](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/9484db94-d711-457d-bc32-260e1bf4a6b9)

- You can enable Create final composition file, and you will end up with a new Blender file called as the original one, plus "_COMPOSITION" (ex: AmazingCube.blend > AmazingCube_COMPOSITOR.blend). There will be two image nodes, the second one is connected to some nodes in order to blur the edges (The first one will be your original render)
- You can enable Use ellipse mask, so the blur will be based on an ellipse shape instead of square shape
- You can use the slider to control the blur size on edges (in pixels)
	(NOTE: Because it is in pixels, you will need to adjust this value depending on final resolution. 15 - 30 pixels is ok for 1920x1080 resolution)

![SRT_10](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/daaa18c0-405c-4ccd-b30e-aa0fa1409084)


### Object border	

- Set your scene settings as usual (file format, resolution, start and end frames, passes, etc).

- Click Enable SRT button in add-on preferences.

![SRT_002_11](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/ac77880f-da56-4d1e-8fb9-3652652f3749)

- Select "Object Border" method.

- Select your desired objects.

![SRT_002_12](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/4550d209-1892-43ae-ba78-4f98dde5c3d0)

- Press "Bake objects" button.

- Now you can press Render Object border.



### Split Layers	

- Set your scene settings as usual (file format, resolution, start and end frames, passes, etc).

- Click Enable SRT button in add-on preferences.

![SRT_002_13](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/a8f5c2d0-0363-41a8-9fe1-b886a43f19a3)

- Select "Split layers" method.

- Select all "foreground" objects and add them to SRT Layer1.

- Select all "background" objects and add them to SRT Layer2.

- Select all "detail" objects and add them to SRT Layer3.

![SRT_002_14](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/6ae93cb8-0793-48fb-85be-dfde2c9d988e)

- You can change any of this settings:

![SRT_002_14-2](https://github.com/OlyDJ/SplitRenderTool/assets/22233240/d4a1ac78-6b61-4fb5-80bc-a1593ed8f698)
