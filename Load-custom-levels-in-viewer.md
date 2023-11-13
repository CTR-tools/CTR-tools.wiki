ctrviewer allows to load CTR levels from BIGFILE.BIG, however it is also possible to load individual LEV files from ```levels``` folder. Before going on, make sure you are familiar with [CTR file formats](https://github.com/CTR-tools/CTR-tools/wiki/File-formats).

# Custom level loading
For this example we'll work with ```Tile Trauma``` level, found in CTR-ModSDK, but you can extract original levels too.
- download ```data.lev``` and ```data.vrm``` files. (TO DO: links?)
- locate ```levels``` folder in viewer's root folder, if it's not there, create one.
- create another folder inside ```levels``` folder, this is where your level files will be stored. The name of this level folder doesn't really matter, but you probably want to call it ```TileTrauma``` or something similar to avoid confusion.
- copy level files to this folder (lev/vrm).
- create a new text file called ```info.xml```. this is where link to the files and level description is stored.
- put the following XML formatted text there:
```
<CustomLevelInfo>
    <LevelName>Tile Trauma</LevelName>
    <LevelFile>data.lev</LevelFile>
    <VramFile>data.vrm</VramFile>
</CustomLevelInfo>
```
- launch viewer and navigate to ```Load level -> Custom levels```. You should be seeing Tile Trauma on the list.

As you probably have noticed already, since LevelFile and VramFile are strings inside the info.xml, you can give it any name you want.

# Custom light map feature
In order to read level vertex colors from a bitmap image, do the following:
- create a PNG file (of any size) inside your level folder (i'll call it "light_map.png")
- draw something in your PNG file and save the changes.
- open ```info.xml```
- add the following additional line inside the CustomLevelInfo block: ```<LightMap>light_map.png</LightMap>```
- now load your level in the viewer. you can toggle texture to get a cleaner look.