This tutorial will guide you trough the process of exporting custom models in CTR model format using model_reader tool.

## Requirements
1. Being able to rebuild BIGFILE.BIG and game ISO (follow the [[Rebuilding the ISO]] tutorial)
2. ```Optional``` Have Blender installed, this tutorial will heavily rely on Blender, but you can use your own 3D editor you're comfortable with, if it supports PLY format.

## Step-by-step guide
1. Download sample file from [samples folder](https://github.com/CTR-tools/CTR-tools/tree/master/samples/crash_custom) (.blend for Blender, .ply for other editors) and open it.
2. You should see a yellow RC car with the red siding, vertex colored, untextured.
3. Select ```File -> Export -> Stanford (*.ply)```
4. On the right side of the export dialog:
   - Tick Format - ASCII checkbox
   - Set Forward = -Z Forward
   - Set Up = Y Up
5. Save your file as crash.ply
6. Drag and drop crash.ply file on the model_reader.exe. It will generate crash.ctr file (you can use GUI tool for this step as well).
7. Move crash.ctr file to ```\bigfile\models\racers\hi``` folder, replacing the original file (you can make a backup).
8. Rebuild the ISO and launch the game.
9. Go to Time Trial and select Crash Bandicoot.
10. Check if your model looks correctly in game.

![Converted model in the game](https://media.discordapp.net/attachments/815756269129826326/818347398689980456/car.jpg)

## Additional notes
1. For the scale reference you can use the default Blender's cube as the in-game kart is roughly ~2m in length. (verify this for the new GTE based scale << 8, << 12) 
2. You can swap other characters too, simply change "crash" name with other names like "cortex", "coco", etc.
3. Other game modes may still show the original model, because it is stored in MPK containers. There are multiple copies of the same model across the game files.
4. If your polygons flicker/disappear/getting covered by other polygons - avoid using long thin polygons, small polygons and don't place vertices too close to each other. Mind the original CTR model resolution, which is only 1 byte per axis (256 unique values) as well as original PSX rendering artifacts (fixed point calculations, lack of z-buffer, etc).
5. Keep in mind the original polycount of ~250. The farther beyond this limit, the higher the chance of severe level rendering artifacts to appear.
6. While the format doesn't limit the amount of faces you can have, it does limit the amount of data you can read from. It means you are limited to 128 colors (7 bits) and 511 texture layouts (9 bits minus 0 for no texture). Amount of vertices is not limited as it's treated as a stream, but there are obvious platform restrictions listed before in (5), for single player mode it allows up to a thousand vertices, but it struggles to render the rest of the game.
7. If your faces are missing, make sure to use "triangulate faces option". If the problem still persists, make sure your faces are not flipped. Enable backface culling option in blender, or highlight the normal direction.

## Adding LODs
Crash Team Racing is able to drop the level of details when model is located far enough from camera. This is achieved by simply storing additional less detailed models and distance from camera value that defines how far the model will disappear. By default there are 4 LOD levels, but you can have more or less LODs depending on your needs.

Default arcade mode LOD levels for opponents:
* hi - 320
* med - 600
* low - 1360
* box - 8192 (box is literally the simplest model, like 10 tris)

You can create model with LODs using GUI tool:
1. Prepare 4 ply files for every LOD level and name accordingly.
2. Drag-drop all 4 files on the GUI tool, it will open CTR tab automatically and populate the list on the right with your models.
3. Press ```Model info``` button and make sure its name is ```crash``` (or another default character name you want to replace).
4. Click on each model on the list and change LOD distance values to your preference (you can refer to the default vales listed above)
5. Save your model.