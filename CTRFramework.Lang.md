[[Home]] \\ [[CTRFramework]] \\ Lang

This namespace contains the code to process localization LNG files found in BIGFILE.BIG. Essentially, it's just an array of strings.

## File format
LNG file format is documented in kaitai-struct here:
https://github.com/CTR-tools/CTR-tools/blob/master/formats/ctr_lng.ksy

## [LNG.cs](../blob/master/ctr-tools/CTRFramework/Code/lang/LNG.cs)
LNG parser. Interprets LNG file as a List<string> and properly saves it back. Japanese glyphs are parsed correctly, but can't save yet.
```C#
//read lang from disk
var lang = LNG.FromFile("some_path\\en.lng");

//export string to a text file
lang.Export("strings.txt");

//replace some entry with a different string
lang.Entries[5] = "New string";

//save changes to a new location
lang.Save("new.lng");
```
## [CharSwap.cs](../blob/master/ctr-tools/CTRFramework/Code/lang/LNG.cs)
CharSwap is a localization helper for languages with swapped glyphs. It takes an extra file with 2 matching lines and uses that as a reference to swap glyphs. More details: [[Game translation]].