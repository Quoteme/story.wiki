### How to create a new Level from a template

1. Download [Tiled](https://www.mapeditor.org/)
2. Download the folder ["/usr/lvl/garten"](https://github.com/Quoteme/story/tree/master/usr/lvl/garten) or [download the entire project](https://github.com/Quoteme/story/archive/master.zip) and extract the folder "usr/lvl/garten"
3. open "garten.json" in tiled
4. you can change the size and everything of the map as you like

This is how it should look like:
![Example](https://i.imgur.com/Be8uBNp.png)

### Legend

When using tiled and editing a layer, you may see that there are different user defined properties it can have.
These are fundamental in order to use tiled not just as a 2D mapeditor, but in order to use it as a 3D voxel editor and more.
Here is a list about all the possible properties a layer can have:

##### Layers

| Property | Type | Effect |
|----------|------|--------|
| ```vox``` | ```Null``` | define this layer as a voxel layer => all blocks in this layer will be added to the level |
| ```collision``` | ```int``` | if this layer is a voxel, this determines at which z position it will be. The smaller, the further behind |
| ```flat``` | ```Null``` | define this layer as a flat layer => all tiles in this layer will be represented as flat 2D sprites (mutually exclusive with ```vox``` |
| ```entityLayer``` | ```Null``` | define this layer to store entities

##### Entities

###### Type
| Type | Effect |
|------|--------|
| ```PC``` | is controllable by the player via keyboard/gamepad |
| ```NPC``` | Is controlled by it's aiGroup |

###### User Properties
| Property | Type | Effect |
|----------|-------|--------|
| ```ai``` | ```url``` | loads the script from the url to use as an AI for this entity |
| ```group``` | ```string``` | name of the group this entity belongs to |
| ```groupHostile``` | ```[group]``` | will attack the specified groups |
| ```groupBystander``` | ```[group]``` | ignores the specified groups |
| ```groupAlly``` | ```[group]``` | will help if a specified group is attacked |
| ```obj``` | ```url``` | loads the obj file located at the relative path to the index.html file to represent this entity |
| ```z``` | ```float``` | defines how far to the front this entity is |

##### Tiles
![These properties can be found when clicking on the tileset options button](https://i.imgur.com/Pv9Q2vt.png)
click on a tile, to set it's properties

| Property | Type | Effect |
|----------|------|--------|
| ```back``` | ```int``` | set the back-facing texture of this voxel to the tile with the specified id+1 (add one to the id) |
| ```front``` | ```int``` | analogue to back |
| ```left``` | ```int``` | analogue to back |
| ```right``` | ```int``` | analogue to back |
| ```top``` | ```int``` | analogue to back |
| ```bottom``` | ```int``` | analogue to back |
| ```friction``` | ```float``` | 0 = no stopping, when entity stops walking, 1=stop immediatly after entity stops walking |

### Preview your level
1. store the folder with your level in "/usr/lvl/your_name"
2. **todo**