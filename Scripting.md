Table of Contents
+ [Included Libraries](https://github.com/xharris/blanke4/wiki/Scripting#)

## Included Libraries
Several libraries are included in the main.lua of every project to aid development. 
+ [HUMP](https://love2d.org/wiki/HUMP) - Gamedev-Powertools: Gamestates, timed function calls, tweening, vectors, object orientation, cameras and signals.
+ [anim8](https://love2d.org/wiki/anim8) - Animation Library for LÖVE.
+ [HC](https://love2d.org/wiki/HC) - a pure Lua library to simplify collision detection.

## Loading Tiled maps
It's best to put the exported tilemap under the assets folder and only use resources that are also under the assets folder.

Layers - The name of the layer determines what it loads. The following layer names are usable:
+ **entity** - Loads entities at their respective x/y coordinates. The **Name** property determines the entity class used.
+ **collision** - Add a **tag** property to this layer to give collision boxes a tag in the code.
+ **Tile Layer** - Add a Tile Layer that uses a resource under the assets folder.

Export as a **CSV .lua** file.

I recommend loading this map in a State or main.lua in order to call the required update and draw methods. Example:
```lua
map_lvl1 = Map("assets.levels.level1") -- loads 'assets/levels/level1.lua'
map_lvl1:update(dt) -- called in state:update() to update collision boxes
map_lvl1:draw() -- called in state:draw() to draw the map obviously

player_data = map_lvl1:getEntity("player") -- retrieves data for an entity with the given name (in this case 'player'). Important for getting x/y coordinates of the entity.

map_lvl1:debugCollision() -- draws collision boxes for map
```