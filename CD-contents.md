The following list describes most of the data found in various versions of Crash Team Racing. Every entry is marked whether it is required or not to be present on the CD for the game to launch.

### SYSTEM.CNF - _required_
PSX "loader" file, links to the executable
Technically, one can build ISO without this file, yet then executable has to be renamed to PSX.EXE and it's not confirmed to work on real console.

### PS-X Executable - _required_
Actual game code. Possible names:
* SCUS_944.26 in NTSC-U
* SCES_021.05 in PAL
* SCPS_101.18 in NTSC-J
* Can also be called KART.EXE, PSX.EXE, SLE__055.65 in demos. Avoid confusion with menu exe, often used on demo discs.

### BIG Data container - _required_
This file contains most of the data used by the game. BIG file doesn't contain filenames, hence the additional list of filenames is needed.
* BIGFILE.BIG - in final versions
* SAMPLER.BIG - in demos

### HWL sfx/music container - _required_
Contains various sfx sounds as well as music sequences used in the game. Possible names/locations:
* KART\KART.HWL
* SOUNDS\KART.HWL

### XA folder - _not required_ (recommended to keep XNF file for DuckStation) 
XA folder contains XA files, which is used to store various jingles (like start race) and various phrases. The sound quality is considerably higher than in HWL.

XNF files are mapping the XA files for specific languages. ENG will describe english phrases, JPN - japanese, etc. In theory allows to swap the language on the fly, yet never implemented.

If missing: neither jingles, nor phrases will play in the game.

### TEST.STR - _not required_
Basically, scrapbook movie.
If missing: scrapbook won't play.

### BANJ folder - _not required_
Contains a japanese exclusive movie and an additional executable that plays this movie.
If missing: bonus movie won't play.

### SPYRO2.EXE and SPYRO2 folder - _not required_
Basically, Spyro 2 demo files. Can be safely removed as it only loads via cheat code.
If missing: after the cheat code is used, the game will freeze, trying to load the missing demo.

### Padding file - _not required_
Does not contain any data. May be called:
* LAST.BIN
* DUMMY.FIL
If missing: won't affect. Padding files are used to prevent sector overflow on real console.

### KART<language>.BIN
Only in demos: Basically, lng files. They moved them into BIG later.

### SAMPLE<num>.VRM
Only in demos: TIM menu backgrounds.