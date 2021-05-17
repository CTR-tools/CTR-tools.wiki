In order to rebuild CTR ISO for modding purposes you can use the tool chain provided in ```iso-rebuild``` folder. Once set up correctly, it allows to rebuild the complete ISO image in 2 clicks.

Tool chain: https://github.com/CTR-tools/CTR-tools/tree/master/iso-rebuild

## Tools used in the tool chain
- ctr-tools - https://github.com/DCxDemo/CTR-tools - for BIG extraction
- mkpsxiso - https://github.com/Lameguy64/mkpsxiso - for ISO building
- [optional] psxlicense - http://www.psxdev.net/forum/viewtopic.php?f=69&t=704 - for region licensing

_Warning, tools are not included in the repo folder! You'll have to download them separately._

## Preparitions
- Download ```iso-rebuild``` folder and copy its contents anywhere on your hard drive. If your folder is ```C:\ctr-rebuild\```, the full path to ```_BUILD.BAT``` will look like ```C:\ctr_rebuild\_BUILD.BAT```.
- Download the tools above and extract to corresponding folders in ```tools``` folder of ```iso-rebuild```
- Check every folder, it contains a guiding placeholder txt file. Once you're familiar with the folder purpose, remove the file (i.e. ```
extract_iso_files_here.txt```)
- Extract all files from CTR ISO to ```ctr_source``` folder. There are multiple ways to perform this step, including various CD mounting software, various ISO editing software, etc. For example, you can use ```CDMage``` for this purpose - a free CD editing tool: https://www.romhacking.net/utilities/1435/
- Make sure you don't have any placeholder files left in ```ctr_source``` folder. An important thing to remember is that older filesystems only allowed 8 chars per filename + 3 chars for extension, so if you have any long names there, it might fail to build. Double check that. You can read more about CD-ROM filesystem in ISO 9660: https://en.wikipedia.org/wiki/ISO_9660
- Now we're fine to run ```_INIT.BAT``` once. it will create a new ```bigfile``` folder with the original bigfile.big contents. You can now edit CTR files in this folder. At this step you might also want to backup your original bigfile.big in case your edits will crash the game, but you can always get the original file from your CD anyways.
- Your workspace is now set up correctly for a basic rebuild.

## Rebuilding
- Now you can simply run ```_BUILD.BAT``` to build the ISO. It will create a new file called ```ctr_rebuild.bin```.

_You don't really need all files to get the game running. You can check the full list of files here: [[CD Contents]]._

## Region awareness
BAT script is meant to run with NTSC-U release version. You might require to slightly edit the script for other versions. This includes:
- update region variable (not really that important)
- update big_name variable, if differs (like sampler instead of bigfile)
- optionally remove/rename ctr_source.xml file to generate a new one

_If you're going to edit BAT files, it is recommended to use Notepad++ or any other editor with BAT syntax support for convenience._

## Rebuilding with XA support
One important thing to learn is that XA files won't work with this setup automatically, hence you won't hear some voicelines and jingles in the game. This is actually an issue with most CD rebuilding software as it usually not designed to support CDXA format. There is, however, a way to rebuild the ISO correctly using this tool chan, but it is a more advanced approach and it will require more steps at the set up stage, including some manual file editing.

A little theory behind this problem:
Most editors extract STR/XA as 2048 bytes per sector, which is incorrect for this media. jPSXdec extracts STR/XA files as raw 2352 bytes per sector. But mkpsxiso tool expects headerless 2336 bytes per sector data, meaning you can't rebuild it correctly. 2352-2336=16, which is the size of xa sector header.

convert2336 is the tool I wrote that looks for STR and XA files in subfolder, loops through 2352 sectors and looks for sync pattern. If pattern is found throughout the whole file, it removes the headers of each sector, converting a 2352 file to a 2336. I don't know how correct is that in terms of the format or checksums, but it works. Maybe you can find other tool to do that. You can find the convert2336 tool in CTR-tools Discord server pinned in #iso-rebuild channel.

Brief description for CD-ROM XA extension: https://en.wikipedia.org/wiki/CD-ROM#CD-ROM_XA_extension

Alternative setup process for XA support
- Copy all files from ISO to ctr_source folder
- Remove ctr_source.xml if any
- Copy all XA files as **raw 2352** using ```jPSXdec``` (or extract XA folder using ```CDMage```)
- Run ```_INIT.BAT```
- Put ```convert2336``` to ```ctr_source```
- Run once (you should notice lots of ++++++++ for every fixed file)
- Remove ```convert2336```
- Update all XA entries type in ```ctr_source.xml``` from "data" to "xa" 
   - from this ```<file name="S20.XA" type="data"/>```
   - to this ```<file name="S20.XA" type="xa"/>```
- Run ```_BUILD.BAT```

## Additional Notes
- You can safely remove STR files from bigfile folder to make it even smaller (simply rename movies to movies1 or such). Those are track previews on level selection screen and they take away like half of the BIG file. You can delete other content you don't currently need to speed up building (i.e. 2p/4p levels, credits, etc).

- you can alter the toolchain to use mkpsxiso built-in licensing capabilities, if you want to provide license file. You can also replace psxlicense with any other licensing tool, or omit this step entirely.

- BAT script launches ePSXe by default, change epsxe_path to your correct path. You can use any other emulator that supports command line startup (at least DuckStation and BizHawk are confirmed to support it).

- BAT script is designed to generate ctr_source.xml only if it doesn't exist. This allows to keep manual changes in place, so you can control the way the ISO is built. This way you can make backups and store additional files in the same bigfile folder, while the script will only compile initial files. If you need however to apply the changes made in the folder to the ISO, you can either edit XML manually or remove it entirely and let it be generated from scratch again. 