In order to rebuild CTR ISO for modding purposes you can use the tool chain provided in ```iso-rebuild``` folder. Once set up correctly, it allows to rebuild the complete ISO image in 2 clicks.

Tool chain: https://github.com/CTR-tools/CTR-tools/tree/master/iso-rebuild

## Tools used in the tool chain
- ctr-tools - https://github.com/DCxDemo/CTR-tools - for BIG extraction
- mkpsxiso - https://github.com/Lameguy64/mkpsxiso - for ISO building
- [optional] psxlicense - http://www.psxdev.net/forum/viewtopic.php?f=69&t=704 - for region licensing

_Warning, tools are not included in the repo folder! You'll have to download them separately._

## Preparitions
- Download ```iso-rebuild``` folder and copy its contents anywhere on your hard drive. If your folder is ```C:\ctr-rebuild\```, the full path to ```_BUILD.BAT``` will look like ```C:\ctr_rebuild\_BUILD.BAT```. A common practice is to avoid spaces in folder name.
- Download the tools above and extract to corresponding folders in ```tools``` folder of ```iso-rebuild```
- Drag-drop CTR ISO image (iso or bin/cue format) on ```_INIT.BAT``` file. This will generate ctr_rebuild folder with all the CD data and ctr_rebuild.xml ISO description file. Inside the ctr_rebuild folder you will also find bigfile folder, containing extracted bigfile.big data.
- Your workspace is now set up correctly for a basic rebuild, you can edit whatever files you want in bigfile folder.

## Rebuilding
- Now you can simply run ```_BUILD.BAT``` to rebuild the ISO from source files. It will create a new file called ```ctr_rebuild.bin```.
- Latest mkpsxiso handles psx licensing for you, no additional steps required. License data is extracted from ISO to license_data.dat file. 

_You don't really need all files to get the game running. You can check the full list of files here: [[CD Contents]]._

## Region awareness
BAT script is meant to run with NTSC-U release version. You might require to slightly edit the script for other versions. This includes:
- update region variable (not really that important)
- update big_name variable, if differs (like sampler instead of bigfile)
- optionally remove/rename ctr_source.xml file to generate a new one

_If you're going to edit BAT files, it is recommended to use Notepad++ or any other editor with BAT syntax support for convenience._

## Additional Notes
- You can safely remove STR files from ```bigfile``` folder to make it even smaller (simply rename ```movies``` to ```movies1``` or such). Those are track previews on level selection screen and they take away like half of the BIG file. You can delete other content you don't currently need to speed up building (i.e. 2p/4p versions of the levels, credits, cutscenes, etc).
- BAT script supports DuckStation and ePSXe by default, change epsxe_path or duck_path to your emu location to launch it automatically. You can also use any other emulator that supports command line startup.