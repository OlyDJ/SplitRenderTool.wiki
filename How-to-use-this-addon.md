### First steps
	
- Due to the nature of SRT, the project file from within its executed will be slightly modified and saved. SRT automatically detects any failure on its processes, and shows a button to fix them (if is the case). Anyway, it is A GOOD PRACTICE to duplicate your original project (to have a backup of it) before use SRT.

- Save your project (IMPORTANT)


### Split Render
	
- Set your scene settings as usual (file format, resolution, start and end frames, passes, etc)

- Click Enable SRT button in addon preferences

- Select "Split Render" method

- Select number of splits (I've managed to render a 16k image with 6 splits in an AMD RADEON 570 4GB, but it depends on the complexity of the project too)
	(NOTE: the more splits, the more time will spent to finish the image)

- And click Render image or Render animation button

- You can separate passes into different files (Only OpenEXR Multilayer format) by enabling Separate layers
- You can enable Use Blender's output, to render files where you want (if output is a folder, the name of files will be "srt_xxxx.xxx")
- You can enable Don't delete cropped files to preserve split files - ???


### Animated border	

- Set your scene settings as usual (file format, resolution, start and end frames, passes, etc).

- Click Enable SRT button in addon preferences

- Select "Animated Border" method

- Jump to the frame you want to add key, expand Animated border settings tab, set the crop region to your liking, and press Add keyframe button.

- You need at least 2 keyframes (obviously) to Bake the animation (in order to setup all frames between keyframes). 

- Once created, adjust Start and End frames to the first and last keyframes you just created, and press "Bake animation". Wait until it finishes playing the animation.
	(NOTE: Additionally you can scroll the timeline to create the bake info, from Blender 3.6 +)

- Now you can press Render animated border button (it will render from start frame to end frame)

- You can enable Create final composition file, and you will end up with a new Blender file called as the original one, plus "_COMPOSITION" (ex: AmazingCube.blend > AmazingCube_COMPOSITOR.blend). There will be two image nodes, the second one is connected to some nodes in order to blur the edges (The first one will be your original render)
- You can enable Use ellipse mask, so the blur will be based on an ellipse shape instead of square shape
- You can use the slider to control the blur size on edges (in pixels)
	(NOTE: Because it is in pixels, you will need to adjust this value depending on final resolution. 15 - 30 pixels is ok for 1920x1080 resolution)