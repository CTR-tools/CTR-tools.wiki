***[WIP]***

## Requirements
1. Being able to rebuild game ISO (follow the [[Rebuilding the ISO]] tutorial)
2. Have some sound editing software installed, for example, [Audacity](https://www.audacityteam.org/).
3. Be familiar with MIDI and PSX VAG formats.

## Preparations
1. Extract files from your game ISO
2. Open GUI tool
3. Select ```File -> Open``` and find your extracted ```KART.HWL``` file (SOUNDS folder) \
   *(alternatively can just drag-drop KART.HWL on the GUI tool)*
4. HOWL tab will open automatically, allowing you to edit its contents.
5. Whenever finished, select ```File -> Save``` or ```File -> Save as``` to save the progress.

## Replace samples
1. Prepare the sample you want to use (compress, normalize, make mono, etc.) and convert to VAG format
2. Open Sample table tab
3. find the sample you want to edit (you can use the textbox above the list to search for the sample)
4. click on the sample
5. on the right, click ```Import VAG``` button
6. select your VAG sample

## Restrictions
### File size
If you want to play song on vanilla exe, HOWL song must fit into 0x5800 bytes (about 22,5kb). Please note that this isn't source MIDI size, but target CSEQ size. The more notes you have, the more space it occupies.

### Loops
HOWL doesn't support looping points, your song must be designed to be an endless loop. This also means you can't have a unique intro (a thing a lot of NES/SNES games did).

### Sample rate
To keep it low, use no more than 8-16khz. there is only 512kb RAM on PSX SPU and that also contains other in-game stuff.

### Instruments
You're limited by the PSX SPU hardware that only allows 24 channels and every percussion sample uses a channel as well. While you can have as many instruments in a track as you want, the more notes are playing simultaneously, the higher the chance to encounter random mutes and chop offs.

### Chords
Chords take up a lot of channels if played using single note commands. Thus if you song is uses let's say powerchrods, you can bake a single chord sample and use that instead. You'll also have to reprogram your MIDI to only call base note instead of a chord. This saves a lot of channels. This also can be used if you have some kind of percussion to always play at the same time, like snare + hand clap. You can render that as a single sample and just use single MIDI clap command, for example. 

### Sample attack offset
Unlike some advanced tracker engines, HOWL doesnt support custom sample starting points, so your samples should not include any extra silence in the beginning.