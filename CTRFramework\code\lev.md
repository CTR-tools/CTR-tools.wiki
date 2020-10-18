This folder contains everything used to process CTR scene (LEV files). It contains arrays of various data, used in the level, almost everything except textures, sounds and player models.

The logical hierarchy of classes in the scene can be loosely represented as follows (does not necessarily reflect actual class dependencies in the code):

* Scene
  * SceneHeader
  * MeshInfo
    * Vertex[]
    * QuadBlock[]
      * TextureLayout[]
    * VisData[]
  * Skybox
  * PickupHeaders[]
  * PickupModels[]
  * AINavFrame[]
  * ... possibly other unknown arrays.
	
# [Scene.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/Scene.cs)
Scene is a logical root class. This class takes LEV file as an input.

# [SceneHeader.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/SceneHeader.cs)
This class defines the data found in the beginning of the file before the first array comes, about 0x200 bytes of data. It contains pointers to other arrays and some global data like background color, players' starting positions, etc.

# [MeshInfo.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/MeshInfo.cs)
Another header, defines 3 different arrays: vertices, faces and the 3rd one assumed to be used for collision or visibility.

# [Vertex.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/Vertex.cs)
Defines CTR basic vertex. Contains 3 values: vertex position XYZ, vertex color, vertex morph color. The last one is used by the engine when game morphs the mesh between low and mid LODs.

# [QuadBlock.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/QuadBlock.cs)
Defines atomic piece of the level. Quadblock defines 9 vertices, that form a single low detailed quad and 4 medium detailed quads. Also, most of visibility and collision flags are stored in this structure.

# [TextureLayout.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/TextureLayout.cs)
Defines the data needed to extract proper texture from VRAM. This includes texture page coordinates, palette coordinates and UV coordinates. Refer to PS1 documentation for more info about texture pages.

# [VisData.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/VisData.cs)
Assumed to be related to collision and/or visibility. Contains a list of linked bounding boxes and some additional data. 

# [Skybox.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/Skybox.cs)
Defines skybox - a set of vertices and face indices.

# [PickupHeader.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/PickupHeader.cs)
Basically used to put dynamic items on map such as crates, wumpa fruits, barrels, armadillos, crystals, CTR tokens, hub doors, etc. Defines location, size, script ID, etc.

# PickupModels
Contains dynamic model mesh + animation. Basically, same content as in external CTR files. Not implemented yet, related code can be found in code\ctr folder

# [AINavFrame.cs](../blob/master/ctr-tools/CTRFramework/CTRFramework.Code/lev/AINavFrame.cs)
Not implemented yet, confirmed to contain AI paths. Assumed to contain 3 sections for each difficulty in the game.