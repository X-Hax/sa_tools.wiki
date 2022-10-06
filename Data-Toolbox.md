Data Toolbox is a set of tools to work with [binary files](https://github.com/X-Hax/sa_tools/wiki/Working-with-Binary-Files).

# Using Data Toolbox
The main window has a tab cotrol. Each tab is a different tool. The following settings are shared across multiple tools:
- Offset/Data Offset is the number of bytes trimmed from the beginning of the binary file. At the moment it is only needed for the X360 version, where the offset is 0xC800.
- Ninja ASCII is an alternative way to export models and animations (motions and actions) as C structs. It outputs NJA/NAM files like in the Dreamcast SDK.

## Binary Data Extractor
This tool lets you extract a single data item (level, model or action) from a binary file.
![Binary Data Extractor](https://github.com/sonicretro/sa_tools/wiki/images/DataToolbox/binary.png)
- Address is the location of the item in the file. The Memory Address checkbox lets you use the memory pointer (key + actual address in the file) instead.

## Struct Converter
This tool lets you convert levels, models and animations to C structs. Models and animations can also be exported as Ninja ASCII, and animations can be exported as JSON. You can use drag-and-drop to add files to the list.
![Struct Converter](https://github.com/sonicretro/sa_tools/wiki/images/DataToolbox/struct.png)

## Split
This tool lets you extract data from a single binary file based on a template supplied with SA Tools. Select the base template and add files to split. You can use drag-and-drop to add files to the list.
![Split](https://github.com/sonicretro/sa_tools/wiki/images/DataToolbox/split.png)
- The Labels combo box lets you configure labels in SAModel files:
1) Address-based labels will name items by their address, e.g. `object_0014AC3C` for an `NJS_OBJECT` located at 0x0014AC3C.
2) Full labels will name items using a label database. We have labels for the X360 prototype (`SonicApp.exe` only) and partial labels for `sonic.exe` in the 2004 PC port. When labels aren't found in the database, address-based labels will be used instead.
3) No labels will strip all metadata from the files. This will reduce their size but item names will be based on the item's location in the model file, not the original binary file.

## SplitMDL
This tool lets you extract data from SA2/SA2B *MDL and *MTN files.
![SplitMDL](https://github.com/sonicretro/sa_tools/wiki/images/DataToolbox/splitmdl.png)

## Scanner
This tool lets you scan through a binary file to find different types of data in them.
![Scanner](https://github.com/sonicretro/sa_tools/wiki/images/DataToolbox/scanner.png)

- The `Base Game` combo box sets game-specific settings such as landtable format, reversed color order for SADX Gamecube or Endianness.
- `Start Address` and `End Address` can be used if you want to scan a specific section in the file.
- `Skip Metadata` will strip all metadata from the files. This will reduce their size but item names will be based on the item's location in the model file, not the original binary file.
- When the `Keep Level Models` checkbox is checked, the scanner will not delete models found to be part of a Landtable.
- When the `Keep Child Models` checkbox is checked, the scanner will not delete models found to be part of another model.
- The `Basic+ Models` checkbox makes the Basic model scanner look for Basic+ models (SADX PC/SADX X360) instead of regular Basic models (SA1 DC, SADX Gamecube).
- `Simple Scan` uses a less strict check to determine whether model data is valid.
- `Short Rotation` treats rotation value in Motions as `short` instead of `int`. Some Chao animations use this.
- The `Nodes` numberic box lets you set the minimum number of nodes to scan for in motions. Motions with less nodes will be discarded. Set the value to 0 to find all motions.
- In `Find Model` mode, the scanner will scan for models similar to the input model. At the moment only Basic and Basic+ models are supported.

## Label Tool
This tool lets you import and export labels embedded into SAModel files using external `.salabel` files.
![LabelTool](https://github.com/sonicretro/sa_tools/wiki/images/DataToolbox/label.png)

- The `Export Labels` radio button makes the tool save all embedded labels to `.salabel` files.
- Cheking the `Erase Internal Labels` checkbox will make the tool clear embedded labels after exporting them. This can be used to reduce the size of SAModel files.
- The `Import Labels` radio button overwrites embedded labels in SAModel files with labels found in `.salabel` files.
- Checking the `Delete Label Files` checkbox will make the tool remove the `.salabel` files after reading labels from them.

