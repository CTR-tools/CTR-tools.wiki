Crash Team Racing has a built-in localization feature in form of localizable string database. By default NTSC-U only uses ```en.lng``` file, but PAL uses full set of languages. Technical LNG file format is described here: https://github.com/CTR-tools/CTR-tools/blob/master/formats/ctr_lng.ksy

## Translation
To translate the game or generally alter strings in the game, you have to:
1. convert LNG file to a plain text file using the ```lang``` CMD tool
2. edit the text file
3. convert it back to LNG
4. [[rebuild the ISO|Rebuilding the ISO]] and check the result
5. repeat steps 2-4 until happy

## Charswap
However, some localizations are trickier, as they altered the game font to represent local symbols using english ASCII characters. Such file will produce the unreadable ascii cypher. Most notable example would be russian bootlegs that may represent letter Ы as a combination of upside-down P and I. To aid the translation process, charswap support is added to lang tool since r12.

To enable charswap:
1. head over to https://github.com/CTR-tools/CTR-tools/blob/master/ctr-tools/cmd_tools/lang/charswap_example.txt
2. download the example file
3. rename to charswap.txt
4. put into the folder where lang tool is located.
5. edit 1st and 2nd line so it corresponds to your redrawn font where line 1 is in english and line 2 is in your target language (make sure your file is UTF-8 encoded).
6. now the tool will be able to convert ascii non-sense to a readable and editable text in your language.

Please note it will only work if you have a redrawn font on your hands (shared.vrm file), it doesn't magically add missing symbols to the game.

*Warning! Make sure to use same charswap file for both import and export.*