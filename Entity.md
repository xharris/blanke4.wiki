A helper class for Entity object. 

To create an Entity without including the helper class remove the following line from the code:
```lua
MyEntity:include(_Entity)
```

# Properties
```lua
    sprite = nil
    x = 0
    y = 0

    -- sprite/animation variables
    sprite_prev = '' 		-- previously used sprites
    sprite_index = ''
    sprite_width = 0 		-- readonly
    sprite_height = 0		-- readonly
    sprite_angle = 0 		-- angle of sprite in degrees
    sprite_xscale = 1
    sprite_yscale = 1
    sprite_xoffset = 0
    sprite_yoffset = 0
    sprite_xshear = 0
    sprite_yshear = 0
    sprite_color = {['r']=255,['g']=255,['b']=255}
    sprite_alpha = 255
    
    -- movement variables
    direction = 0
    friction = 0
    gravity = 0
    gravity_direction = 0
    hspeed = 0
    vspeed = 0
    speed = 0

    -- previous sprite position
    xprevious = 0
    yprevious = 0

    -- initial sprite position
    xstart = 0
    ystart = 0
```

# Methods

## Main
```lua
    update(dt)
    draw()
```
update, draw - both methods must be called in the state or main game loop
 

## Events
```lua
    preUpdate(dt)
    postUpdate(dt)
    preDraw()
    postDraw()
```
preUpdate - called before doing calculations with gravity, direction, speed, etc.

postUpdate - called after...


preDraw - called before drawing the sprite

postDraw - called after...


## Sprite
```lua
    addAnimation(index_name, sprite_name, frames, durations, onLoop)
```
addAnimation - adds an animation to the built-in animation array (_sprites) using the [anim8](https://github.com/kikito/anim8)
 library.
> **index_name** - the name of the animation when it is stored in the array

> **sprite_name** - the name of the sprite to use (can be created in sidebar)

> **frames, durations, onLoop** - arguments for newAnimation from anim8

Example:
```lua
    self:addAnimation('walk', 'spritesheet0', {'1-2', 1}, 0.4)
    self.sprite_index = "walk"
```
The above code adds an animation named **"walk"** using a sprite added to the library that has the name **spritesheet0**. The animation uses the first two columns and the first row of the animation. Then it is given a speed of 0.4. In order to actually show the sprite, **sprite_index** is set to **"walk"**.

## Movement
```lua
    Number distance(other)
    void move_towards_point(x, y, speed)
```
distance(other) - returns the distance between self and **other (Entity)** by their x/y values

move_towards_point(x, y, speed) - sets the **speed** and direction of self so that it is traveling towards **(x, y)**. **NOTE**: This method does not reset _self.speed_ and _self.direction_ to its original values.
