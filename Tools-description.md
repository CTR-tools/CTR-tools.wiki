A brief description for every tool in the pack.

## CTRFramework
CTRFramework is a shared DLL you can use in your own projects. It is designed to contain a parser and required data for every supported format.

## bigtool
Extracts/builds BIGFILE.BIG.

Usage: you can drag'n'drop big and txt files on the tool's icon or you can use command line.

Extracting example: bigtool.exe C:\example\bigfile.big
* This will create a text file containing a list of all files and a folder with actual extracted contents. 
* Some files will be named based on the filelist.txt entries. Current list only fits NTSC-U and NTSC-J release versions of the game.
* Zero-byte files are not exported at all (helps with SAMPLER.BIG from demos).

Building: bigtool.exe C:\example\bigfile.txt
* Given the file list, it will generate BIGFILE.BIG. Please note: it will overwrite existing file.
* If the file listed doesn't exist, it will be written to BIG as a zero-byte entry (for example useful to remove STR thumbnails).

## mpktool
Planned to be an extractor for mpk files. As of now just prints the list of contained models.

Usage: mpktool.exe C:\example\somefile.mpk

## lng2txt
Converts LNG files into text files and back. LNG files contain all the strings used in the game, thus allows to localize the game in any language based on latin alphabet.

Usage: lng2txt.exe C:\example\somefile.lng
* Note: | is considered a new line character

## model_reader
This tool takes a single CTR scene (\*.lev file) or a folder as an input and exports textured and vertex colored mesh of the level for low and mid levels LODs in modified OBJ format (vcolor support by MeshLab). Hence MeshLab is recommended as an intermediate converter.

Usage:\
modelreader.exe C:\example\somefile.lev\
modelreader.exe C:\example\
* Import tested in MeshLab and Blender.
* Also supports ctr files as an input, but only outputs some info.
* Ply support is temporarily dropped.

Coco park exported example: https://imgur.com/a/v22A1Xk

## howl
Extracts CSEQ and BNK files from KART.HWL.

Usage: howl.exe C:\example\kart.hwl
* This will create kart.hwl_data folder with all the sequences and sound banks.

## cseq
Reads CSEQ files and exports to MIDI. See project dependencies.

Usage: use File menu or drag-drop CSEQ file on the application window.
* Single CSEQ file may contain multiple sequences.
* Click sequence on the list to show its tracks/instruments.
* Double-clicking the track will bring MIDI file save dialog.
* Use "patch MIDI instruments" option in case if custom instrument mapping is available. You can also add own mappings, see ctrdata.json for the reference.

## viewer
Loads and displays CTR scenes in 3D space. Put lev files in levels folder. All lev files are loaded at once, which may be used to load all 5 hub maps. Meant to be used with an XInput controller (XBOX360 Controller or similiar).