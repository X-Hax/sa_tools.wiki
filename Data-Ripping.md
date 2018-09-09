Many people want to use SA Tools exclusively to extract assets (such as character models, stages, prop models, and animations) from Sonic Adventure, Sonic Adventure 2, and the [Sonic Adventure AutoDemo](https://tcrf.net/Proto:Sonic_Adventure_(Dreamcast)/AutoDemo). This is a valid use case that we do support.

## Downloading the Tools
- Download the tools [from here](http://mm.reimuhakurei.net/SA%20Tools.7z)
- Extract them to a folder. For organizational purposes, it is recommended to extract them near a game folder but directly within one. The tools' locations do not need to have a relationship to the game paths.

## Intro to the Split Tools
Extracting assets from the game is done with a family of tools called 'Split'. They do exactly what the name suggests - search through the game's data files, they use an file called a Data Mapping that describes where in a binary file the desired data resides.

## Launching the Split Tools
- Start working by opening up /SA Tools/ProjectManager/ProjectManager.exe
- Click the 'Manual Split Tools' button (pictured below)

![Project Manager Buttons](https://github.com/sonicretro/sa_tools/blob/Docs/Documentation/images/project_manager_split_tools.png)
- You will be greeted by the UI below:

![Split window](https://github.com/sonicretro/sa_tools/blob/Docs/Documentation/images/project_manager_split_window.png)
- The drop-down marked in blue is for selecting which file of the data source. The following options are valid:
   - bin || dll (This is a binary file like Sonic.exe, 1st-read.bin, or CHRMODELS.dll)
   - MDL (This is a Sonic Adventure 2 model file)
- In the File field, enter the file path to the data source
- In the Data Mapping field, enter the file path to the *.ini file that describes where the data resides within the File
- In the output folder, specify a folder where the files will be extracted to.

If you would like to perform a Split operation on multiple files at once, you can use the 'add split job' and 'remove split job' buttons to add another file to the batch. The interface will expand to include another set of fields.

When you are ready to perform the split operation, click the 'Do Split' button (highlighted in green)