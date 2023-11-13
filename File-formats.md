This article provides a brief description for the various file formats found in Crash Team Racing Games. Some game data does not contain any extensions within the game, so they were chosen to reflect the type of content as close as possible.

### BIG: [[CTRFramework.Big]]
Main game data container for the majority of the game content, hence the "big file". This is a simple chunk of data with the table of size/offset to the file, used to recover the exact sector the file is located at. Big file doesn't contain any filenames, hence most of the files extracted were manually renamed to reflect its content. Possible names:
* bigfile.big - found on retail releases and leaked betas
* sampler.big - found in various demos

### LEV: [[CTRFramework\code\lev]]
This is a container for game scenes. A game scene typically contains of static level mesh, various animated dynamic models, a skybox, AI paths, powerups etc. It is used for both game levels, cutscene sequences, credits and such. Basically, everything in the game is a scene, including main menu, intro cutscenes and various game modes.

### VRM: [[CTRFramework.Vram]]
A simple container for pre-baked raw VRAM data in TIM format. May contain 1 or 2 TIM images, copied directly to VRAM. Textures are typically stored in an indexed 4-bit format (16 colors). Palettes included, but LEV file is required to extract texture data correctly.

### CTR: [[CTRFramework\code\ctr]]
Additional 3D model format that supports animation. Typically used for every model that can be animated (characters, animals) and/or instanced multiple times (crates, wumpas). Can be a part of LEV, MPK or as a standalone file.

### MPK: [[CTRFramework\code\mpk]]
This is a container for multiple CTR animated models. Typically stores characters and weapons required for certain game mode. Also contains definitions for UI textures.

### LNG: [[CTRFramework.Lang]]
Localization files. Bascially, an ordered list of strings. Every string within the game has an index, found in the localization file. This allows to change game language on the fly at run time.

### HWL [[CTRFramework.Sound]]
SFX/music container for the CTR sound engine known as "howl" due to the magic label in the header. All the samples and music sheets are stored in this file. Typically the file is called KART.HWL and can be found in SOUNDS or KART folder.

### CSEQ [[CTRFramework.Sound]]
Custom music sequences found in HWL files. A single CSEQ file contains instrument/percussion definitions as well as multiple music sequences. For example, every game level CSEQ file contains level theme and 2 mask themes. This is done to minimize required CD reads.

### BNK [[CTRFramework.Sound]]
Sound bank, a labeled set of headerless VAG samples. Possibly, standard libWESS format, since similiarly stuctured files were found in Doom (PSX).

# Misc
### STR/XA
Default PS1 audio/video formats. The content can be extracted by jPSXdec. CTR uses STR for Scrapbook video and level thumbnail previews. XA audio is used for the voice acting, as well as some rendered jingles.