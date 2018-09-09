## Downloading the Tools
- Download the tools [from here](http://mm.reimuhakurei.net/SA%20Tools.7z)
- Extract them to a folder. For organizational purposes, it is recommended to extract them near a game folder but directly within one. The tools' locations do not need to have a relationship to the game paths.
- Start working by opening up /SA Tools/ProjectManager/ProjectManager.exe

## Creating a new project.
The point of entry for all new mods is now the Project Manager. Load it by starting /SA Tools/ProjectManager/ProjectManager.exe

### First-Time Project Manager config.
The first time you run Project Manager, it will need some information from you. Specifically, it needs to know where your games are. It's ok if you only have one of the games installed. Click the 'browse' button for the game you want to locate (SADXPC, or SA2PC) and then use the folder browser to specify the folder that contains either sonic.exe or sa2app.exe.

### New Project
In the project menu, select 'New Project'. In the dialog that appears, give your project a name. Don't use any characters that would be invalid for a folder name. Select whether you want it to be SADXPC or SA2PC, then click 'create'. The program will spend a noticable amount of time splitting all of the data out from the game's files. SA2 Note: not everything will be split this way. For some things, you will need to split the data manually (GUI for this not yet implemented).

For reference, the project's source data will be saved to /game_path/Projects/project_name/ You shouldn't need to mess with things in this folder for most mods, with the primary exception being new content like textures and audio that would normally go in the /system/ or /gd_PC/ folders. Anything you put into those folders will get copied to the proper location by the build process.

## Editing the Project
When the project is done being created, you will be greeted by the Project Actions screen. Here you can select a tool to modify the project with, or build the project.

### Tools:
- [SADXLVL2](https://github.com/sonicretro/sa_tools/wiki/SADXLVL2) is for modifying game stages. You can modify or generate completely new:
  - level geometry
  - SET (object) layouts
  - CAM (camera) layouts
  - MI (Mission) layouts
  - Splines
- SADXTweaker2 is for modifying various game-data. You can change:
  - (make a complete article for sadxtweaker 2)
- [SAMDL](https://github.com/sonicretro/sa_tools/wiki/SAMDL) is for replacing and editing in-game models. It will soon have features geared specifically towards character mods.