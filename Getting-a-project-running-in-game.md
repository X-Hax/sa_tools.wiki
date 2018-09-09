## About Building Projects
The process of converting the data in your Project folder into a folder of assets that the mod loader can use is called 'building'. Each game's build process behaves differently:

SADX:
There are two kinds of ways to 'build' a mod for SADXPC: ini mods (simple) and dll mods (advanced). Ini mods are simple data replacements. Dll mods are custom code models that can also have data embedded in them. DLL mods have the most power and can do anything that INI mods can do.

What kinds of things can be done for each type?
Ini:
- Level modifications
- Simple object replacements (enemy models, prop models and )
- Texture lists
- No code compiling required!

Dll:
- custom code
- complete character mods (face morphers, joint welds)
- Anything the Ini mods can do, and more.
- Code compiling required.

Either:
- Texture edits
- SET edits
- CAM edits

SA2:
More info coming soon

## Auto-Build
If you're creating an INI mod and don't need any C++ code at all, use this. Click on either Auto-Build, or 'Build and Run'. The two options are identical aside from one difference: if you click 'Build and Run', the game will start as soon as the build is complete.

## Manual Build
If you're making a more complicated mod (like one that uses C++ code), use the 'manual build' option. It will open a window that allows you to select which data files will be exported. You can export to either INI or C++. If you choose the C++ option, the C++ files will be exported to the /game/Projects/project_name/source/ folder. Otherwise, you will be prompted for the location to save the ini files. Usually this is /game/mods/project_name/

You will then need to add the ini files as entries to /game/mods/project_name/mod.ini

    Name=Test Project
    Description=Testing the new SA Tools pipeline
    Author=You
    EXEData=exeData.ini