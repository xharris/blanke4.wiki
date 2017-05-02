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
    sprite_speed = 1            -- multiplies the speed of the current animation (0.5 = half speed, 2.0 = twice as fast)
    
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

    -- collision detection
    shapes = {}  		-- hitboxes created using addShape()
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
    Number distance_point(x, y)
    void move_towards_point(x, y, speed)
```
distance(other) - returns the distance between self and **other (Entity)** by their x/y values

distance(x, y) - same except uses a given **x/y** rather than another Entity

move_towards_point(x, y, speed) - sets the **speed** and direction of self so that it is traveling towards **(x, y)**. **NOTE**: This method does not reset _self.speed_ and _self.direction_ to its original values.

## Collision detection
```lua
    void addShape(name, shape, {args}, tag)
    void setMainShape(name)
    void removeShape(name)
```
addShape(name, shape, {args}, tag) - adds a **shape** to the entity's **self.shapes[name]** and gives it the optional **tag**. **tag** is helpful for checking the tag of a shape in `entity:onCollision()` when iterating through `other_shapes`.

Usable shapes and their args:
* rectangle {x, y, width, height}
* circle {x, y, radius}
* polygon {x1, y1, x2, y2, x3, y3, ...}
* point {x, y}

setMainShape(name) - affects the position of the sprite when the collision shape moves. Sprite will be anchored to main shape.

removeShape(name) - removes a shape from the entity...

```lua
self.onCollision["entity_shape"] = function(other, sep_vector)
    ...
end
```
A collision event is called whenever an Entity shape collides with something. **other** is the shape this hitbox is colliding with. It contains a variable **other.tag** that can be used to check the type of object that is colliding. **sep_vector** is the separating vector in the collision. It points in the opposite direction of the collision.

```lua
self:collisionStop()  -- stops the entity from moving 
self:collisionStopX() -- stops the entity from moving horizontally
self:collisionStopY() -- stops the entity from moving vertically
```
These methods can be called within **self.onCollision** to affect how the entity reacts to collisions.

## Debug
```javascript
    void debugSprite()
    void debugCollision()
```
Can be placed in draw methods to draw the entity's debug boxes and whatever. More documentation to come.