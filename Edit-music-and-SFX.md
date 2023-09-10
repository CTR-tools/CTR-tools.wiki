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
If you want to play the song on the vanilla exe, it must fit into 0x5800 bytes (about 22,5kb). It was likely an arbitrary choice to fit any original songs. Please note that this isn't source MIDI size, but target CSEQ size. The more notes you have, the more space it occupies.

### Loops
HOWL doesn't support looping points, your song must be designed to be an endless loop. This also means you can't have unique intros (a lot of NES/SNES games did it for example).

### Sample rate
To keep it low, use no more than 8-16khz. there is only 512kb RAM on PSX SPU and that also contains other in-game stuff.

### Instruments
You're limited by the PSX SPU hardware that only provides 24 channels (and every percussion sample uses a separate channel as well). While you can have many instruments in the song, the more notes are playing simultaneously, the higher the chance to encounter random mutes and chop offs. Also don't forget other in-game sounds are using the same hardware: you will compete for free channels with the kart engine, game sfx, char taunts, etc.  

### Chord baking
Chords take up a lot of channels if played using single note commands. Thus if your song uses a powerchrod, you can bake a single chord sample and use that instead. You'll also have to reprogram your MIDI to only call base note instead of a chord. This saves a lot of channels. This also can be used if you have some kind of percussion to always play at the same time, like snare + hand clap. You can render that as a single sample and just use single MIDI clap command, for example. 

### Sample offset
Unlike some advanced tracker engines, HOWL doesn't support sample starting point offsets, so your samples should not include any extra silence in the beginning - the attack must come as soon as possible, the sooner - the better. If you utterly need to keep the data before the hit point, you can try to compensate that by offseting your MIDI commands a little.

### Multiple samples per instrument
HOWL doesn't support multiple samples per instrument. You can however overcome it by splitting your notes across different tracks and assigning different samples of the same instrument to those tracks. Let's say you have a high and low piano melody, if you split those into 2 separate tracks, you can use C5 sample for high and C3 sample for low. This is a trick that japanese intro and main menu songs use, for example.

### Root note
The root note in HOWL is 60 or C5, so if you want an easy MIDI conversion, just provide a C5 sample. This is more of a general design rule, but don't just blindly use C5 sample. If your melody is built around C4, instead of stretching C5 sample down the octave, you'd probably want to use C4 source sample to somewhat increase the quality of your melody. Be aware that either you'll need to find the correct C5 frequency for that sample (octave up/down buttons may help) or shift your entire MIDI track an octave up or down - a trick you can see used often in the original CTR.