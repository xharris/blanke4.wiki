Table of Contents
+ [Included Libraries](https://github.com/xharris/blanke4/wiki/Scripting#included-libraries)
+ [BlankE library](https://github.com/xharris/blanke4/wiki/Scripting#blanke-library)
    + [Globals](https://github.com/xharris/blanke4/wiki/Scripting#globals) - global variables/functions
    + [Util](https://github.com/xharris/blanke4/wiki/Scripting#util) - math stuff, helper functions
    + [Map](https://github.com/xharris/blanke4/wiki/Scripting#map) - Tiled map loading
    + [Entity](https://github.com/xharris/blanke4/wiki/Scripting#entity---documented-elsewhere) - library object
    + [View](https://github.com/xharris/blanke4/wiki/Scripting#view-aka-camera) - aka Camera
    + [Effect](https://github.com/xharris/blanke4/wiki/Scripting#effect) - shader effects
    + [Debug](https://github.com/xharris/blanke4/wiki/Scripting#debug) - in-game console printing
    + [Dialog](https://github.com/xharris/blanke4/wiki/Scripting#dialog) - display text on the screen for a little while
    + [Net](https://github.com/xharris/blanke4/wiki/Scripting#net) - simple networking
    + [Save](https://github.com/xharris/blanke4/wiki/Scripting#save) - saving/loading game data on the fly
    + Hitbox - collision handling
    + Image
    + Scene - built-in scene editor
    + Tween - transitions for variables and what-not
    + Input - input handling. One object to group multiple inputs.

## Included Libraries
Several libraries are included in the main.lua of every project to aid development. Some libraries can be turned off through IDE settings (they won't be packaged with game).
+ [HUMP](https://love2d.org/wiki/HUMP) - Gamedev-Powertools: Gamestates, timed function calls, tweening, vectors, object orientation, cameras and signals.
+ [anim8](https://love2d.org/wiki/anim8) - Animation Library for LÖVE.
+ [HC](https://love2d.org/wiki/HC) - a pure Lua library to simplify collision detection.
+ [printr](https://github.com/robmiracle/print_r) - Lua based table printing funciton similar to the PHP print_r function
+ [luasocket](http://w3.impa.br/~diego/software/luasocket/) - adds http.get(url) to luasocket and includes json library. use json.decode() to decode json results.
+ [LUBE](https://love2d.org/wiki/LUBE) - multiplayer library that will also include helper libraries soon (WIP).
+ BlankE - Extra set of files I created to aid in game dev. documented below.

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

Example GIF for ```sinusoidal(50, 200, 0.8)```

![](https://github.com/xharris/blanke4/blob/master/wiki/sinusoidal.gif)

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

other function(s)
```lua
removeTile(x, y, tileset_name, [layer_name]) -- tileset_name is the image used for the tileset. If layer_name is not supplied, removes from all layers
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

Properties
```lua
Entity follow_entity -- Entity set using follow()
number follow_x, follow_y

string motion_type -- none, linear, damped
number speed
number max_distance

number angle -- degrees
number rot_speed -- rotation speed
string rot_type -- none, linear, damped

number scale -- zoom percentage (in = 2, normal = 1, out = 0.5)
number zoom_speed 
string zoom_type -- none, linear, damped

number shake_x, shake_y -- change these using shake() method
number shake_intensity -- speed/intensity of shaking
number shake_falloff -- how long it takes for shaking to stop (higher values are QUICKER)
string shake_type -- smooth, rigid

number port_x, port_y
number port_width, port_height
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
shake(x, y) -- shake the camera. Calling shake(amt) will set x and y to same value.

mousePosition() -- returns global x/y of mouse (not relative to the camera)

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

### Effect
Cool built in shader effects. Example:
```lua
local player
local myEffect

function load()
    player = Player()
    myEffect = Effect('grayscale')
    myEffect.factor = 0.5
end

function draw()
    myEffect:draw()
    player:draw()
    myEffect:clear()

    -- or --

    myEffect:draw(function()
        player:draw()
    end)
end
```

**Effect** - an effect that can be drawn
```lua
Effect(name)
draw(draw_function) - draw_function can be a function passed in for drawing things and not having to worry about calling clear()
send(name, value) - send a parameter to shader
clear() - clears ALL shaders
```

**EffectManager** - used to add new effects. Has one method, new().
```lua
EffectManager.new{
	name = 'grayscale',
	params = {['factor']=1},
	code = [[
        extern number factor;
        
        vec4 effect( vec4 color, Image texture, vec2 texture_coords, vec2 screen_coords ){
            vec4 pixel = Texel(texture, texture_coords );
            
            number average = (pixel.r + pixel.b + pixel.g)/3.0;
            
            pixel.r = pixel.r + (average-pixel.r) * factor;
            pixel.g = pixel.g + (average-pixel.g) * factor;
            pixel.b = pixel.b + (average-pixel.b) * factor;
            
            return pixel;
        }
	]]
}
```
new(...) - adds an effect to the effects library with the given **name**. Then it can be accessed using *Effect("name")*.
**params** can contain any value and are sent to the shader on draw. There is a fourth parameter not listed above. The fourth parameter can be a function that overrides the built-in *Effect:draw(func)*.

### Debug
Print red text in the top-right corner of the screen. Somewhat useful if you don't want the extra console window, but still want to check some variable values.

Methods
```lua
Debug.log(String text) -- prints to the console
```
More to come later for this one.

### Dialog
Print text to the screen like dialog in an rpg. At the moment there is only one effect available.

Example:
```lua
local new_dialog

function load()
    new_dialog = Dialog(0, 100, game_width) -- creates a Dialog instance at the position (0, 100) that wraps around once the text exceeds game_width
    new_dialog.type = "typewriter"
    new_dialog.addText("hello there")
    new_dialog.addText("are you lost?")
    new_dialog.playAll()
end

function draw()
    -- draw dialog
    new_dialog:draw()

    -- draw player and stuff
    ...
end
```

Properties
```lua
String type = "normal" -- "normal"/"typewriter", effect to use while printing text (only 2 so far)
Number font_size = 12
Number text_speed = 20 -- speed for typewriter type
String align = "left" -- "left"/"center"/"right", horizontal justification
Number delay = 2000 -- milliseconds before next text is played when using playAll()
love2d.Font font_obj -- premade love2d Font object. Can be changed if needed.
```

Methods
```lua
void draw() -- won't appear if this is not called
void setFont(love2d.Font font) -- set font_obj
void addText(String text) -- adds text line to dialog queue
void play() -- play the next text in the queue
void playAll() -- play all text in the queue
void reset() -- clear texts added
```

### Net
Quick and painless networking for multiplayer games

Example:
+ Run two instances of this example. Press "h" in one, and "j" in the other and see what happens.
```lua
function load()
    Net.onConnect = function(id)
        Debug.log(id)
    end

    Net.onDisconnect = function(id)
        Debug.log(id)
    end	

    Net.onReceive = function(data)
        Debug.log(data)
    end
end

function keyreleased(key)
    -- press "h" key to host the server
    if key == "h" then
        Net.host()
    end

    -- press "j" key to join the server
    if key == "j" then
       Net.join()
    end
end
```

Properties
```lua
number entity_update_rate = 500 
bool is_init = false

-- networking callbacks
function onReceive = nil
function onConnect = nil
function onDisconnect = nil

String address = "localhost"
Number port = 12345
```

Methods
```lua
host(port) -- port optional
join(address, port) -- address, port optional
```

### Save
Library to save/load game data. Useful for saving information about game progress or high scores.

Methods
```lua
void write(String key, ? value) -- saves any value to the given key
? read(String key) -- reads the value from the given key
bool has_key(String key) -- checks if a given key exists in the current file

void open(String filename) -- opens the save file with the given name. Automatically called at the start of any game.
void save() -- saves the file. This is called AUTOMATICALLY after Save.write()
```