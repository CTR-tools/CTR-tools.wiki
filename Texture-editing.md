This tutorial will guide you through the process of texture editing using CTR-tools-gui.

# Steps to follow

1. Extract bigfile using the latest bigtool (or big tab in gui tool), otherwise make sure your files use lev/vrm extensions
2. Open vram tab in gui tool
3. Drag-drop lev (!) file on the form or use browse button. lev and vrm files should be located in the same folder.
4. Upper textbox is for LEV file path; lower textbox is for texture replacements folder (default is newtex, same as in viewer)
5. Select required texture levels and press extract textures: it will create texLow, texMed and texHigh folders.
6. Browse the folders, pick the textures you want to replace, copy them over to replacements folder (newtex).
7. Edit textures. _Important!_ you have to make sure texture size stays the same, as well as the image should only contain 16 colors. You can achieve that by either saving to some 4 bit format or using posterize-like effects. The best results are achieved by using color quantization tools as it weights colors by usage and provides multiple dithering options for best results.
8. When you're happy with your textures, press pack to vram button. that's it! vram file is now ready to be used in the game.
9. Rebuild bigfile, rebuild iso, launch game. You can perform this in 2 clicks by using iso-rebuilding scripts ([[Rebuilding the ISO]])

For a quick sample you can refer to https://github.com/CTR-tools/CTR-tools/tree/master/samples/texture_replacement \
You can use these replacement texture in ctrviewer too by copying files to newtex folder. or load the edited level directly

# Additional info

1. Debug vram dumps checkbox dumps grayscale images of vram after the change. the test_old file is only created if it doesn't exist, so you can compare to the earliest state (probably original).
2. Tool creates a backup file automatically if it doesn't exist (data.vrm.bkp). Press restore from backup button to replace vrm file with existing bkp file.
3. Be aware that high res textures may be using multiple palettes, hence might not work as intended.
4. There are actually 3 levels of mid textures, tool only exports the largest one at this point.