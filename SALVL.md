***Note: This is using images from an older version of the software. Some things may look different.***

SALVL (formerly SADXLVL2) is a level editor for Sonic Adventure games. It is mainly meant for editing SADX PC (2004) level layouts but it also has limited support for other games.

## Navigating the Editor
![SALVLoverview](https://user-images.githubusercontent.com/23312549/107664681-05b9eb80-6cd0-11eb-822e-4cc43d17f940.jpg)

### 3D Viewport
The *3D Viewport* (highlighted in yellow) is the primary window into the scene. You can use it to fly around and view the stage from various angles, select move and rotate objects within the scene, and various other tasks.


See [3D Editor Controls](https://github.com/sonicretro/sa_tools/wiki/3D-Editor-Controls) for default camera controls.

### Scene Graph
The Scene graph (highlighted in blue) shows a list of everything inside of the level that can be edited, sorted by type. You can select items here and it will function in exactly the same way as if you had clicked the item inside of the Viewport. The Scene graph supports multi-select by holding the SHIFT key.

### Inspector
Every object in the game world has many properties associated with it, and many times the game have properties that cannot be manipulated directly in 3D space via the viewport. For this reason, the Inspector (highlighted in green) will display as much information as possible about the currently selected object (_In the case of multiple selected objects at once, it will display information that is common across the entire selection_). 

### Character Select
The character select behaves exactly like you expect it would. Click on a character's icon to switch their version of the stage. Note that this only changes the currently loaded SET and CAM layouts, as all characters share stage geometry.

### Model Library (under construction)
The model library (highlighted in red) is a [palette](https://en.wikipedia.org/wiki/Palette_window) that contains a series of 3d models, stored in memory until you decide to add them to the stage. You can add a model from the model library to the stage by clicking on it and dragging the icon into the 3d viewport. You can import external 3d model files (obj and sa1mdl formats supported) into the Model Library by using the File->Import->To Model Library menu option.

### Transform Handle Tools
SALVL uses a feature called a Transform Handle for manipulating the selected stage objects. The transform handle resides in the 3D viewport and is directly manipulated by the mouse, using a click and drag action.

The following menu buttons alter the behavior of the transform handle
![Transform Tools](https://user-images.githubusercontent.com/23312549/107671538-46693300-6cd7-11eb-9497-37615b174eb2.png)