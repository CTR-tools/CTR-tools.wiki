[[Home]] \\ [[CTRFramework]] \\ Vram

This namespace contains the code to operate PSX VRAM in a Crash Team Racing specific way. The implementation is not generic enough to be used by other projects of any sort, but can be used as a reference.

## File formats covered
* TIM - native PSX texture format
* VRM - Crash Team Racing TIM stream

## [TextureLayout.cs](../blob/master/ctr-tools/CTRFramework/Code/vrm/TextureLayout.cs)
Native CTR texture layout in VRAM. Kaitai definition is a part of LEV file format. Basically, a descriptive header for the image data, virtually packs all the TIM header data in a 12 bytes struct.

```C#
//you'll mostly see this struct parsed in a stream
var layout = TextureLayout.FromReader(reader);
```

## [Tim.cs](../blob/master/ctr-tools/CTRFramework/Code/vrm/Tim.cs)
Sony native texture format. Implements CTR specific texture handling, allows to extract System.Drawing.Bitmap object given the TextureLayout.

```C#
//define the vram location
Rectangle region = new Rectangle(0, 0, 1024, 512);

//create a new empty Tim image, given the size and bit depth
Tim tim = new Tim(region, BitDepth.Bit16);

//draw some other Tim on our newly created one
//note how no location is given, cause it's stored in the Tim header
tim.DrawTim(anotherTim);
```

## [CtrVrm.cs](../blob/master/ctr-tools/CTRFramework/Code/vrm/CtrVrm.cs)
Parses VRM file (a CTR specific stream of consecutive TIMs). Typically game data only contains 1 or 2 TIM images in a single VRM file.

```C#
//parse VRM file
CtrVrm ctr = CtrVrm.FromFile("somepath\\file.vrm");

//convert multiple TIM textures to a single TIM that represents VRAM state
Tim tim = ctr.GetVram();
```

## [BMPHeader.cs](../blob/master/ctr-tools/CTRFramework/Code/vrm/BMPHeader.cs)
Intermediate helper classes used to convert raw data to System.Drawing.Bitmap objects. Allows to combine raw data with palettes, as well as able to generate grayscale palette in case of missing one.

## [TextureReplacer.cs](../blob/master/ctr-tools/CTRFramework/Code/vrm/TextureReplacer.cs)
Handles texture replacement feature. User is expected to provide TextureReplacerContext with all the required data (mostly paths and some options) then call TryReplace method.

```C#
var textureReplacer = new TextureReplacer() {
  Context = new TextureReplacerContext() { <settings go here> }
}

textureReplacer.TryReplace();
```