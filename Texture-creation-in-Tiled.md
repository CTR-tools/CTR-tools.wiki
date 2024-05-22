CTR engine uses a complex LoD system, using various techniques to achieve its final picture (you can read more in [[Level rendering]] and [[Quadblock]]).

The most essential part that defines the game's look and feel is the way the up close textures are treated. The approach is similar to NES/SNES era games where your typical background layer had to be assembled using smaller square images, aka tiles. Artists were able to produce fantastic backgrounds using as little VRAM as they possibly could, reusing same tiles, mirroring and rotating them. This is what helped to create huge JRPG worlds using just a small tileset. Here's one example from Papu's Pyramid. The artist have created a big direction sign using only 2 tiles - a corner tile and a "half-arrow" tile. 

![tiles_example_sign_yellow](https://github.com/CTR-tools/CTR-tools/assets/13422696/0fc860e5-cca1-40a4-93bc-65a6071d1004)

## Creating your first CTR texture
Since the approach is similar to map creation, we can actually use Tiled map editor to create our materials.
* https://www.mapeditor.org/

First of all, prepare your source tiles. The recommended size is 64x64 per tile. In case you'll go low on vram, you can reduce the size to 64x48. This ensures it leaves exactly 24 pixels stripe, for texture packer to fit smaller lod levels in. Here's the small 128x128 texture containing 4 tiles I will use for our first material. The choice here is simple - it's a photo of actual tiles, naturally divided into squares, so we don't have to care about matching them together and can freely rotate and mirror every individual piece. You can throw in more pieces for variety, but remember that the goal is to fit into limited VRAM and you only have about 2048x512 of 4bit texture space! (even less in reality, cause there is one 256x256 page reserved for characters and you still need to store palettes.)

![marble2_tiles](https://github.com/CTR-tools/CTR-tools/assets/13422696/412d0625-de94-4bf4-bf73-3fcc6149a62d)

* In Tiled select File -> New -> New tileset, set tile width and tile height to 64px and select your source texture. You can also split them to separate files and use Type: Collection of images.
* Now select File -> New -> New map. Set map size 'fixed', width and height - 8 tiles, tile size - 64px both width and height. If done correctly, it should tell the map size in 512x512.
* Congratulations, you're in the map editing mode now. Click on any of the available tiles on the right pane and then draw something on your texture. Use X, Y and Z keys to mirror and rotate individual pieces.
* Save the result and compose another 3-4 variations using the same tileset. 

![image](https://github.com/CTR-tools/CTR-tools/assets/13422696/4de7601e-32fc-4187-add2-4d0ff8f5e849)

Here are two texture I came up with: a corner piece and an edge middle piece.

![image](https://github.com/CTR-tools/CTR-tools/assets/13422696/7396736d-ad11-4cf1-86e4-c6c3a89306aa)
![image](https://github.com/CTR-tools/CTR-tools/assets/13422696/33e3aa95-011f-4f80-9249-3857e0442aec)

And this is what it looks like in Blender, mapped to some mesh. You can notice the texture spans across 4 quads. This is the general rule you should keep in mind while designing your tracks.

![image](https://github.com/CTR-tools/CTR-tools/assets/13422696/33581fe5-bdfc-4508-a6ef-bc643a6f26db)

Once you have a texture map file on your disk (tmx), you can use a tool to automatically create all textures required by CTR engine.

## Guidelines

For future larger scale projects it is recommended to structure your files. For example, create separate folders for textures and tilesets, as well as keep names consistent between tilesets and the maps that use it.

Also avoid using any color quantizers (aka color reducers) manually in the process, you want to keep source textures in your project, so you can modify it later without any losses in quality. Basically, leave it for the toolset to handle. But if you're aware of the limitations and still want to do it manually, keep in mind that every single tile is converted to 16 bits separately, so if you'll attempt to quantize your entire tileset to 16 colors, it will result in a very low color imagery, looking much worse than it is actually able to in the game.