[[Home]] \\ [[CTRFramework]] \\ Shared

This namespace contains various generic helper classes, aimed to shrink down the repeating IO code as well as generic types like vectors.

## [BinaryReaderEx.cs](../blob/master/ctr-tools/CTRFramework/Code/shared/BinaryReaderEx.cs)
Extends default ```BinaryReader``` with various additional methods to read various types in a single line (i. e., null terminated fixed length string, big endian int32, array of uints, etc.).

## [BinaryWriterEx.cs](../blob/master/ctr-tools/CTRFramework/Code/shared/BinaryReaderEx.cs)
Same as above, but for a ```BinaryWriter```.

## [Helpers.cs](../blob/master/ctr-tools/CTRFramework/Code/shared/Helpers.cs)
Various static helper methods such as:
* checksum calculators
* IO extensions, file backups
* embedded resource wrappers

## [HelpersPanic.cs](../blob/master/ctr-tools/CTRFramework/Code/shared/HelpersPanic.cs)
A configurable logger. Supports various levels of reporting and outputs.

```C#
//if we are in the object, pass this as first param. class name will be reported.
Helpers.Panic(this, PanicType.Error, "Some message");

//if it's a static method, you can just pass a string
Helpers.Panic("my static class", PanicType.Warning, $"some value: {someValue}");
```

## [InstanceList.cs](../blob/master/ctr-tools/CTRFramework/Code/shared/InstanceList.cs)
Contains ```Instance``` and ```InstanceList``` classes to replicate instance functionality of kaitai-struct. Used to read an object or a list of objects from the stream (object must implement ```IRead``` interface).

```C#
//read scene header at the beginning of the scene
var header = Instance<SceneHeader>.FromReader(br);

//read 64 texture layout from the current reader position into a list
int ptrTextures = 0x25800;
int numTextures = 64;
List<TextureLayout> textures = InstanceList<TextureLayout>.FromReader(reader, ptrTextures, numTextures);
```