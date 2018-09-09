# SADXLVL2
SADXLVL2 is the editor for SADXPC (2004) stage layouts.

## Navigating the Editor
![](https://github.com/sonicretro/sa_tools/blob/Docs/Documentation/images/SADXLVL2_Editor_Overview.png)

### 3D Viewport
The *3D Viewport* (highlighted in magenta) is the primary window into the scene. You can use it to fly around and view the stage from various angles, select move and rotate objects within the scene, and various other tasks.

### Navigating the Viewport
The default controls for the viewport are as follows:
- Hold Middle Mouse Button + mouse motion: Move the viewport
- Hold Middle Mouse Button + Alt + mouse motion: Rotate the viewport
- Hold Middle Mouse Button + Ctrl + mouse motion: Zoom the viewport
- F: Zoom to selected object
- X: Change Camera mode

_These controls are customizable. You will find the customization option here:_

![](https://github.com/sonicretro/sa_tools/blob/Docs/Documentation/images/sadxlvl2_editor_customization_location.png)

_See the [Customizing Editor Controls](https://github.com/sonicretro/sa_tools/wiki/Customizing-Editor-Controls) page for more info._

### Scene Graph
The Scene graph (highlighted in Cyan) shows a list of everything inside of the level that can be edited, sorted by type. You can select items here and it will function in exactly the same way as if you had clicked the item inside of the Viewport. The Scene graph supports multi-select by holding the SHIFT key.

### Inspector
Every object in the game world has many properties associated with it, and many times the game have properties that cannot be manipulated directly in 3d space via the viewport. For this reason, the Inspector (highlighted in green) will display as much information as possible about the currently selected object (_In the case of multiple selected objects at once, it will display information that is common across the entire selection_). 

### Character Select
The character select behaves exactly like you expect it would. Click on a character's icon to switch their version of the stage. Note that this only changes the currently loaded SET and CAM layouts, as all characters share stage geometry.

### Model Library
The model library (Highlighted in red) is a [palette](https://en.wikipedia.org/wiki/Palette_window) that contains a series of 3d models, stored in memory until you decide to add them to the stage. You can add a model from the model library to the stage by clicking on it and dragging the icon into the 3d viewport. You can import external 3d model files (obj and sa1mdl formats supported) into the Model Library by using the File->Import->To Model Library menu option.

### Transform Handle Tools
SADXLVL2 uses a feature called a Transform Handle for manipulating the selected stage objects. The transform handle resides in the 3d viewport and is directly manipulated by the mouse, using a click and drag action.

The following menu buttons alter the behavior of the transform handle
![](https://github.com/sonicretro/sa_tools/blob/Docs/Documentation/images/SADXLVL2_transform_tools.png)