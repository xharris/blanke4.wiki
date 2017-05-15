Table of Contents
+ [Included Libraries](https://github.com/xharris/blanke4/wiki/Scripting#included-libraries)
+ [Loading Tiled maps](https://github.com/xharris/blanke4/wiki/Scripting#loading-tiled-maps)
+ [BlankE library](https://github.com/xharris/blanke4/wiki/Scripting#blanke-library)

## Included Libraries
Several libraries are included in the main.lua of every project to aid development. 
+ [HUMP](https://love2d.org/wiki/HUMP) - Gamedev-Powertools: Gamestates, timed function calls, tweening, vectors, object orientation, cameras and signals.
+ [anim8](https://love2d.org/wiki/anim8) - Animation Library for LÖVE.
+ [HC](https://love2d.org/wiki/HC) - a pure Lua library to simplify collision detection.
+ [BlankE]() - Extra set of files I created to aid in game dev.

## Loading Tiled maps

## BlankE library

### Globals
```lua
mouse_x, mouse_y -- mouse position in window
game_width, game_height
game_time -- milliseconds since game loaded
```

### Util
```lua
table hex2rgb(string hex) -- converts hex ('#ffffff'/'#fff') to rgb ({255,255,255})
number lerp(a, b, amt, t) -- returns a number that is a percent (amt) between values a and b
? ifndef(var, default)
number random_range(n1, n2) -- returns a random integer between n1 and n2 (inclusive)
number sinusoidal(min, max, speed, start_offset)
```
ifndef(var, default) - checks if **var** is defined. If not, this returns **default**. If it is defined, it returns **var**.

sinusoidal(min, max, speed, start_offset) - usually used for creating smooth back and forth movement. This is a function that returns a value between **min** and **max**. The value moves between min and max at **speed**. **start_offset** is a percentage.

### Map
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

### [Entity](https://github.com/xharris/blanke4/wiki/Entity) - documented elsewhere

### View (aka Camera)
Making a view to follow an Entity
```lua
local player
local view1

function load()
    player = Player()
    view1 = View()

    view1:moveTo(player) -- immediately puts the camera on the player
    view1:follow(player) -- only needs to be called once. This view will follow this entity until set otherwise.
end

function draw()
    view1:attach() 
    player:draw()
    -- call other draw methods like map:draw(), etc...
    view1:detach()
end
```

Functions
```lua
moveTo(Entity) -- moves camera to Entity. Affected by 'motion_type' and 'speed'
moveToPosition(x, y) 

snapTo(Entity) -- snaps camera immediately to Entity
snapToPosition(x, y)

follow(Entity) -- 

rotateTo(angle) -- rotate camera to angle in DEGREES
zoom(scale) -- zoom camera by percentage (2 = zoom in twice as much, 0.5 = zoom half way out)

attach()
detach()
```

attach()/detach() - call these two functions in a draw method. Things drawn between these methods are affected by the camera's position. Things drawn outside the methods are static.

Things to call between:
+ Entity being followed by camera.
+ The map
+ Other entities such as enemies, coins, poop...

Things to call outside:
+ Score
+ Health
+ Menus
+ UI Stuff...