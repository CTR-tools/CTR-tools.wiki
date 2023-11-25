A brief description for every tool in the pack. Since most of the tools are command line tools, please refer to [[Double click conversion]] if you're uncomfortable with command line or drag-n-dropping.

## CTRFramework.dll
CTRFramework is a shared library you can use in your own projects. It is designed to contain a parser and required data for every supported format, as  well as additional data like filename lists for different game versions, etc. Every tool requires this file to be present in tools folder.

## bigtool
bigtool can extract and build BIGFILE.BIG.
Usage: you can drag'n'drop big and txt files on the tool's icon or you can use command line.

Extraction: ```bigtool.exe C:\example\bigfile.big```
* This will create a text file containing a list of all files and a folder with actual extracted contents. You must use this file later to rebuild BIG (don't modify it if you're not sure what you're doing!).
* Zero-byte entries are treated as missing file (helps with SAMPLER.BIG from demos).
* Most files from every known version are given a name based on either original Naughty Dog leftover strings or a made up short descriptive name based on the content.

Building: ```bigtool.exe C:\example\bigfile.txt```
* Given the file list, it will generate BIGFILE.BIG. Please note: it will overwrite existing file, if any.
* If the listed file doesn't exist, it will be treated as a zero-byte entry (for example, useful to remove STR thumbnails).

The basic version detection algo description inside the tool:
1. Calculate BIGFILE.BIG MD5 checksum
2. Compare to the list of known files from versions.xml
3. If MD5 found, use known list of filenames to extract
4. If no checksum found, tool selects the filelist based on the amount of files.

## model_reader
model_reader is used to extract (and compile if supported) most of the graphics related content in the game. It supports lev, ctr, mpk and obj/ply files. It is recommended to use MeshLab as an intermediate converter, because it supports custom OBJ with vertex color definition. Keep in mind, that there are certain limitations of the tool that are caused by the fact that the formats are not fully understood yet.

Supported formats:
* LEV - Input only - game scenes, including tracks and cutscenes. Extracts level mesh for low and med LoD, textures, models and skybox.
* CTR (OBJ/PLY) - Limited input/limited output - dynamic models, can be either a part of LEV (like seals, spider, crate), or a separate file (like trophy girls). Animated files are not supported. OBJ or PLY ASCII models are converted to CTR.
* MPK - Input only - a container for multiple CTR files. Also contains texture definitions for all the models inside, as well as UI.

Usage:\
```modelreader.exe C:\example\somefile.lev``` \
```modelreader.exe C:\example\```
* Import tested in MeshLab and Blender.

Coco park exported example: https://imgur.com/a/v22A1Xk

## ctrviewer
Loads and displays CTR scenes in 3D space. Recommended to be used with an XInput controller (XBOX360 Controller or similiar), mouse input is supported as well. Put bigfile.big in root folder to be able to select files from the menu or put lev/vrm files in levels folder. Check readme for a detailed description https://github.com/CTR-tools/CTR-tools/blob/master/ctr-tools/ctrviewer/readme.md

## howl
Handles all the audio in the game. Extracts CSEQ and BNK files from KART.HWL. Converts CSEQ to patched MIDI as well. Minor XNF support.

Usage: ```howl.exe C:\example\kart.hwl```
* This will create kart.hwl_data folder with all the sequences and sound banks.

## lng2txt
Converts LNG files into text files and back. LNG files contain all the strings used in the game, thus allows to localize the game in any language based on latin alphabet.

Usage: ```lng2txt.exe C:\example\somefile.lng```
* Note: | is considered a new line character

While translating, keep in mind that you cannot change string order and add or remove entries. Also, you're limited to the original CTR charset.

# bash_dat
This utility handles minor Crash Bash branch in CTR-tools. It is a "swiss-knife" tool supporting multiple files at once. You can:
* Split CRASHBSH.DAT into separate file (put DAT and PSX EXE in the same folder and use PSX EXE as drag-drop PSX EXE on the bash_dat)
* Split SFX files into native PSX VB/VH/SEQ files
* Export textures from TEX files
* Export some models from MDL files

## CTR-tools-gui
Intended to be a frontend for all CTRFramework functionality in a single app, which might be easier to access, but less convenient in some scenarios.

### cseq tab
Reads CSEQ files and exports to MIDI.

Usage: use File menu or drag-drop CSEQ file on the application window.
* Single CSEQ file may contain multiple sequences.
* Click sequence on the list to show its tracks/instruments.
* Double-clicking the track will bring MIDI file save dialog.
* Use "patch MIDI instruments" option in case if custom instrument mapping is available. You can also add own mappings, see ctrdata.json for the reference.

### vram tab
Used to extract textures from LEV and pack modified textures back to vrm file.
Refer to [[Texture editing]] for a guide.