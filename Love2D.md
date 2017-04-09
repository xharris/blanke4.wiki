## Included Libraries
Several libraries are included in the main.lua of every project to aid development. 
+ [HUMP](https://love2d.org/wiki/HUMP) - Gamedev-Powertools: Gamestates, timed function calls, tweening, vectors, object orientation, cameras and signals.
+ [anim8](https://love2d.org/wiki/anim8) - Animation Library for LÖVE.

## Assets
Every project has an assets folder which stores images, sounds, and any nonsense that is added to the project. Whenever a build is created this folder is simply copied to the build directory. To access resources, you must be sure to import them first using the following line:
```lua
local assets = require "assets"
```
Here is an example of accessing library resources. If you imported an **image** in the IDE and named it **"img_ronald"**, you can get the image using:
```lua
local assets = require "assets"
local my_image = assets:img_ronald()
```
_assets:img_ronald()_ will call love.graphics.newImage() and return an Image.

If you want to use **extra libraries** and want it to be packaged along with the game when it is built, just put it in this assets folder.

## Platformer (outdated, will update soon&trade;)
```Lua
function player:init(x, y) 
    self:include(_Entity)
    
    self.x = x
    self.y = y
    
    self:addShape("main", "rectangle", {0, 0, 32, 32})
    self:addShape("jump_box", "rectangle", {4, 30, 24, 2})
    self:setMainShape("main")
        
    self.friction = 0.05
    self.gravity_direction = 90
    self.gravity = 1
    
    self.move_speed = 80    
    self.can_jump = true
    self.jump_power = 250
    
    self.onCollision["main"] = function(other, sep_vector)
        if other.tag == "ground" then
            -- ceiling collision
            if sep_vector.y > 0 and self.vspeed < 0 then
                self:collisionStopY()
            end
            -- horizontal collision
            if math.abs(sep_vector.x) > 0 then
                self:collisionStopX() 
            end
        end
	end
    
    self.onCollision["jump_box"] = function(other, sep_vector)
       	if other.tag == "ground" and sep_vector.y < 0 then
                -- floor collision
           	self.can_jump = true 
		self:collisionStopY()
        end 
    end
end

function player:preUpdate(dt)
    local k_right = love.keyboard.isDown("right")
    local k_left = love.keyboard.isDown("left")
    local k_up = love.keyboard.isDown("up")
    
    -- horizontal movement
	if k_right or k_left then
        if k_left then
	    self.hspeed = -self.move_speed    
        end
        if k_right then
           self.hspeed = self.move_speed 
        end
    else
       	self.hspeed = 0 
    end
    
    -- jumping
    if k_up and self.can_jump then
        self.vspeed = -self.jump_power
        self.can_jump = false
    end	
end	

return player
```