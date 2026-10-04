[[Home]] \\ [[CTRFramework]] \\ Models

Models namespace is located in ctr folder.

## File format
File format is a bit hard to document via descriptive languages, because it doesn't define data sizes. Text description of the format is available here:
https://github.com/CTR-tools/CTR-tools/blob/master/formats/txt_ctr.txt

## [CtrModel.cs](../blob/master/ctr-tools/CTRFramework/Code/ctr/CtrModel.cs)
Core model class. Describes the contents of a single "ctr" file. As a separate file entry used to store standalone character models. Can be included in scene as instanced model. Contains a list of CtrMesh entries.

* VRAM quirk: if included in LEV file, model uses LEV file vram. If standalone, it depends on model usage. Characters use shared.vrm, podium uses cutscenes.vrm. It up to user to provide proper VRAM.

```C#
// load model
var model = CtrModel.FromFile(filename);
// load vram
var vram = CtrVrm.FromFile(vrampath).GetFullVram();
// export model with textures
model.Export(path, vram);
```

## [CtrMesh.cs](../blob/master/ctr-tools/CTRFramework/Code/ctr/CtrMesh.cs)
A single mesh entry in a CtrModel. Usually represents some LoD level, but can also store multiple unrelated models (one instance - 1-8 numbers, LoD switch is used to swap between them).

```C#
// iterate over meshes and print mesh name
foreach (var mesh in model)
  Console.WriteLine(mesh.Name);
```

## [CtrDraw.cs](../blob/master/ctr-tools/CTRFramework/Code/ctr/CtrDraw.cs)
CtrDraw is a drawing command primitive. It contains flags, and indices for vertex position, color and texture. Optimized CtrDraw encodes a tristrip drawing, but can still be used for inefficient triangle rendering.

## [CtrFrame.cs](../blob/master/ctr-tools/CTRFramework/Code/ctr/CtrFrame.cs)
CTR frame is basically a list of vertices with a separate offset value. A static model contains a single frame.

## [CtrAnim.cs](../blob/master/ctr-tools/CTRFramework/Code/ctr/CtrAnim.cs)
Animated models may contain a list of animation. Animation is a set of CtrFrames. Typical animation set for a char model is turn, reverse, bump and jump.

## [CtrDelta.cs](../blob/master/ctr-tools/CTRFramework/Code/ctr/CtrDelta.cs)
Crash Team Racing vertex streams are encoded using delta compression. The compression format is carried over from Crash Bandicoot 2. Individual delta instance stores base position, used for calculations, and tells how much bits are stored in the bit stream for this delta (refer to format description for detailed info).