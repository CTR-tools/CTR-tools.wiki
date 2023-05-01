Crash Team Racing is a multilingual application, as we know PAL release allows to choose from 6 different european languages. This is achieved by keeping all the text and sounds in separate files that the game can load at runtime.

The sound data is usually heavy, so american and japanese releases only provide sounds for target languages. However, text translation files (referred to as .lng in ctr-tools) are just a few kilobytes in size, so they are easily included in every release. Then the game code does something like this: LoadLangFile(langIndex). There are 8 options for langIndex in total: 0 - ja, 1 - en, 2 - uk, 3 - fr, 4 - de, 5 - it, 6 - es, 7 - ne

So here is the list of gameshark codes to change text language in non-european releases via patching the above mentioned function. All codes are provided for english language (0001). If you want another language, replace 1 with anything between 0 and 7. Keep in mind that this code has to be applied before the game starts, cause the function is called just once in the very beginning.

Fun fact: infamous "missing text" PAL bug is actually caused by language being initialized to 0, which is japanese, but japanese font is never loaded, hence no letters.

Japanese version patched to use english text video example: https://www.youtube.com/watch?v=euf-TfxkIUA

### NTSC-U Retail (SCUS_944.26)
8003c818 0001

### NTSC-U September Beta [Review Copy] (SLU__060.71 in ePSXe)
8003b538 0001

Attention! This is the code that would do the same thing, but it doesn't work, cause translation files were not done yet in this version (all english).

### NTSC-J Retail (SCPS_101.18)
D003475c 00EA\
1003475c 0001

Attention! Unfortunately language swap freezes Cortex Castle in this version.

### NTSC-J Extended demo (PCPX_961.83 or SLU__063.84 in ePSXe)
D0034128 00EA\
10034128 0001