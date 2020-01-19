While we have tried to create a keybinding layout that feels familiar to users of existing 3d software, sometimes there is truly no beating your own custom setup. The editor programs provide the functionality to customize the control mapping inside of the Editor Preferences menu.

# Keybind Editor Location
In every editor program, there is a Preferences menu. It looks like so:
![Editor options menu](https://github.com/sonicretro/sa_tools/blob/Docs/Documentation/images/editor%20options%20editor.png)

- The _Input Options_ panel (Yellow) has everything related to controls
- The _Configure Keyboard_ Shortcuts button (red) allows for re-binding the editor controls
- The _Reset Default Keybinds_ button resets the keybindings to the defaults

After opening the keybind editor, there will be a short delay (this is known). Afterwards you will see the following:
![Keybind editor](https://github.com/sonicretro/sa_tools/blob/Docs/Documentation/images/KeybindEditor.png)

Each of the squares in the grid is its own unique item, called an **Action Binding**. Each **Action** represents something the editor can do.
- The Action Name is at the top of its box, in the upper left hand corner
- Main Key describes which keyboard key will activate the action
- Modifier describes if a modifier key is necessary to activate the action. Hold the modifier key down before pressing the main key.
- 'Alt key' is an alternate key. Use it instead of the main key, if you prefer.

# Keybind Data Location
All keybinds are stored in the same folder as each program's executable. So for example, the keybinding for SADXLVL2 would be 'keybinds.ini' in SA Tools/SADXPC/SADXLVL2/keybinds.ini. **It is NOT recommended to hand-edit this file**. If you experience problems with your keybinding, you can delete this file and the editor will re-generate a new one from the default keybindings.

# Camera Navigation Actions
Actions relating to camera motion have some unique behaviour described here. Start camera motion mode by using the 'camera move' action. Just hold it down. While this action is active, the Camera Look and Camera Zoom actions will let you use the mouse motion to perform zooming and rotation operations on the camera.


***
# Developer Notes
For those who want to contribute code to the toolkit, especially those who want to use the keybinding system in new editors or update the existing editors, we will now cover the input system from a technical implementation perspective.

## Action Mapping List
[ActionMappingList](https://github.com/sonicretro/sa_tools/blob/master/SAEditorCommon/UI/ActionMappingList.cs) is responsible for storing a list of action to input mappings. In addition to being able to instantiate an empty new list and construct an arbitrary one via the ActionKeyMappings<> List, it can serialize and deserialize action mappinngs to disk.

## Action Input Collector
The [ActionInputCollector](https://github.com/sonicretro/sa_tools/blob/master/SAEditorCommon/UI/ActionInputCollector.cs) is an event-emitting system that you can subscribe to whenever you'd like to know when actions have changed state. To be notified when an Action has either started or released, subscribe to the OnActionStart and OnActionRelease events respectively.

### Driving The Input Collector
Due to architectural limitations, the input collection does not automatically hook into the editor inputs. Therefore you will need to feed the input collector yourself. To do so, call the **KeyDown** and **KeyUp** methods whenever you'd like to register a key press or clear event.